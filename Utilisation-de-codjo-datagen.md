## Configuration des droits d'accès
Ajout d'un noeud ```roles``` permettant de définir la gestion des droits d'acces. 

Dans cet exemple, le rôle consultation pourra utiliser tous les handler dont l'identifiant commence par 'select' et ne vérifiant pas 'select*AdminLog'. 

```
<roles>
    <role id="consultation">
       <include>select*</include>
       <exclude>select*AdminLog</exclude>
    </role>

    <role id="administration_vl">
       <include>**FundPrice**</include>
       <include>PortFolioCodification*</include>
       <exclude>selectAllTruc</exclude>
    </role>
</roles>
```

## Les entités

### Contraintes
Il est possible maintenant de générer des clés étrangères sur une table. Exemple : 
```
...
<feature>
	...
    <sql-constraint/>
	...
</feature>
...
<foreign-keys>
    <link id="FK_TABLE_MERE1_TABLE_FILLE" table="com.agf.TableMere1">
        <field from="portfolioCode" to="isinCode"/>
        <field from="automaticUpdate" to="automaticUpdate"/>
    </link>
    <link id="FK_TABLE_MERE2_TABLE_FILLE" table="com.agf.TableMere2">
        <field from="portfolioCode" to="isinCode"/>
        <field from="totoDate" to="automaticUpdate"/>
    </link>
    ...
</foreign-keys>
 ...
```  

### Indexes
Génération des indexes sur une table (clé primaire et autres). Exemple : 
```
...
<feature>
    ...
    <sql-index>
        <idx type="primary-key" name-prefix="X1_" clustered="true"/>
        <idx type="index" name-prefix="X2_" unique="true" clustered="false">
            <field name="portfolioCode"/>
            <field name="dividendDate"/>
        </idx>
        <idx type="index" name-prefix="X3_" unique="false" clustered="false">
            <field name="isinCode"/>
        </idx>
    </sql-index>
    ...
</feature>
...
<primary-key>
    <field name="period"/>
    <field name="valuationDate"/>
</primary-key>
 ...
```

### Jointures
Définition des jointures avec d'autres tables (pas encore implémentée). Exemple : 
```
...
<links>
    <link id="Nom de la jointure1" table="com.agf.TableLiee1">
        <field from="portfolioCode" to="isinCode"/>
        <field from="automaticUpdate" to="automaticUpdate"/>
    </link>
    <link id="Nom de la jointure2" table="com.agf.TableLiee2">
        <field from="totoDate" to="automaticUpdate"/>
    </link>
    ...
</links>
 ...
```

### Attributs sur handler-sql
Ajout d'attribut pour la feature handler-sql permettant d'indiquer si le handler retourne la PK. 

<table>
<tr>
<th>Attribut</th><th>Valeurs</th><th>Optionnel</th><th>Description</th></tr>
<tr>
<td> return-pk </td>
<td> true/false </td>
<td> oui </td>
<td> Indique si le handler doit retourner la PK de l'entité</td>
</tr>
<tr>
<td> transaction </td>
<td> true/false </td>
<td> oui </td>
<td> Indique si le handler participe à la transaction ou non</td>
</tr>
<tr>
<td> force-transaction-mode </td>
<td> true/false </td>
<td> oui </td>
<td> Permet de forcer l'utilisation d'un select en transaction ou d'un update/delete/insert hors transaction </td>
</tr>
</table>

Exemple : 
```
<handler-sql id="NeoSelectHandler" return-pk="false">
    <attributes>
        <name>portfolioCode</name>
    </attributes>
    <query>
        select d.PORTFOLIO_CODE as portfolioCode
        from AP_DIVIDEND d
    </query>
    <arg type="java.sql.Date">date</arg>
</handler-sql>
<handler-sql id="TransacNeoSelectHandler" return-pk="false" transaction="true" force-transaction-mode="true">
    <attributes>
        <name>portfolioCode</name>
    </attributes>
    <query>
        select d.PORTFOLIO_CODE as portfolioCode
        from AP_DIVIDEND d
    </query>
    <arg type="java.sql.Date">date</arg>
</handler-sql>
```

### Factory sur handler-sql : les handlers dynamiques
Il est possible de configurer un handler SQL pour que la requete SQL soit construite par une factory. Un attribut est ajouté sur la balise query. 

La classe de factory doit : 
* Etre accessible à partir du package du handler.
* Avoir un constructeur public sans argument.
* Et une méthode accessible ayant la signature : String buildQuery(final Map args) 

Il est possible de définir une classe factory qui a une méthode ayant la signature String buildQuery(final Map args, AbstractSqlHandler handler). 
Cette classe peut surcharger la méthode fillquery (elle doit implémenter l'interface ```QueryParameterFiller``` de ```codjo-mad```) avec le paramètre with-parameter à vrai, cela permet de manipuler des paramètres de requetes au format java (util pour des classes multibase qui manipules des dates par exemple).

Pour cela il faut ajouter l'attribut with-handler="true". 

Attribut|Valeurs|Optionnel|Description
--------|-------|---------|-----------
factory | nom de classe | oui | Nom de la classe de factory
with-parameter | true/false | oui, false par défaut | La classe de factory doit implémenter l'interface ```QueryParameterFiller``` de ```codjo-mad```

Exemples : 
```
<handler-sql id="NeoSelectHandler">
    <attributes>
        <name>portfolioCode</name>
    </attributes>
    <query factory="com.agf.truc.QueryBidule"/>
    <arg type="java.sql.Date">date</arg>
</handler-sql> 
```

###Handler multi-select
Le multi select permet de créer une table qui contiendra les pk d'une séléction. 

Il génére 3 handler-sql : 
* Un create de la table.
* Un drop de la table.
* Un insert dans la table.

<table>
<tr>
<th>Element</th><th>Attribut</th><th>Optionnel</th><th>Description</th></tr>
<tr>
<td> multi-select </td>
<td> handler </td>
<td> non </td>
<td> Prefixe des noms des handlers générés </td>
</tr>
<tr>
<td> multi-select </td>
<td> selection-table </td>
<td> non </td>
<td> Nom de la table temporaire (doit commencer par #) </td>
</tr>
<tr>
<td> parameters </td>
<td> - </td>
<td> non </td>
<td> Liste des arg </td>
</tr>
<tr>
<td> arg </td>
<td> type </td>
<td> non </td>
<td> Type java utilisé dans le handler insert généré </td>
</tr>
<tr>
<td> arg </td>
<td> sql-name </td>
<td> non  </td>
<td> Nom sql de la colonne dans la table temporaire </td>
</tr>
<tr>
<td> arg </td>
<td> sql-type </td>
<td> non  </td>
<td> Type sql de la colonne dans la table temporaire </td>
</tr>
<tr>
<td> arg </td>
<td> precision </td>
<td> non </td>
<td> Precision sql de la colonne dans la table temporaire </td>
</tr>
<tr>
<td> arg </td>
<td>  non  </td>
<td> Nom java de la colonne, utilisé dans le handler insert </td>
</tr>
</table>

Exemples : 
```
<multi-select handler="selectBcpDeTrucs" selection-table="#SELECTION">
    <parameters>
        <arg type="string" sql-name="ACTION_CODE" sql-type="varchar" precision="20">actionCode</arg>
        <arg type="BigDecimal" sql-name="CODE_NUM" sql-type="numeric" precision="2,5">codeNum</arg>
    </parameters>
</multi-select>

Le résultat généré donne : 

<handler-sql return-pk="false" transaction="false" id="selectBcpDeTrucs_TempCreate">
    <query>
        create table #SELECTION (
            ACTION_CODE varchar(20) not null,
            CODE_NUM numeric(2,5) not null,
        )
    </query>
</handler-sql>
<handler-sql return-pk="false" transaction="false" id="selectBcpDeTrucs_TempDrop">
    <query>
        drop table #SELECTION
    </query>
</handler-sql>
<handler-sql force-transaction-mode="true" return-pk="false" transaction="false" id="selectBcpDeTrucs_TempFill">
    <query>
        insert into #SELECTION values (
            ?
            ,?
        )
    </query>
    <arg type="string">actionCode</arg>
    <arg type="BigDecimal">codeNum</arg>
</handler-sql>
```

### Le requêteur

Pour pouvoir utiliser le requêteur au niveau d'un écran liste d'une table, il faut utiliser les balises ```<handler-requetor/>``` et ```<doc-structure/>```.

Exemple pour une table AP_TRANSACTION :
```
<feature>
        <generate-all/>   
   <handler-requetor id="__transactionRequetorHandler__">
   </handler-requetor>     
        <doc-structure/>
</feature>
```


**Remarques concernant le bouton 'Affiche toutes les données'**

Contrairement à ce que l'on pourrait penser, le bouton 'Affiche toutes les données' des écrans liste n'affiche pas toutes les données mais rafraîchit la sélection courante. Ainsi, si le requêteur renvoie deux enregistrements, le fait d'appuyer ensuite sur le bouton 'Affiche toutes les données' ne modifie pas la sélection (il n'affiche que ces deux enregistrements et non toute la table).

**Alias dans le requêteur**

Voici comment différencier dans une IHM du requêteur les noms logiques de  deux ou plus tables qui pointent au même referenciel (par exemple Personnes pour Manager et pour Sponsor).

Exemple d'alias dans le requeteur :
```
<entity name="com.agf.gabi.data.CakeShare" table="AP_CAKE_SHARE">
...
<handler-requetor id="__allCakeShare__">
...
<link to="REF_PERSON as Manager">
<key from="SHARE_MANAGER_CODE" to="PERSON_CODE"/>
</link>
<link to="REF_PERSON as Sponsor">
<key from="SHARE_SPONSOR_CODE" to="PERSON_CODE"/>
</link>
...
</handler-requetor>
</entity>
```

Notez le **"as Manager"** et **"as Sponsor"** dans la valise ```link to```. Dans l'IHM du requêteur, l'utilisateur pourra différencier entre les sponsors et managers (qui pointent vers la même table de referenciel) lors de l'utilisation du requêteur.

### Attributs sur user-quarantine
Ajout d'attribut pour la feature user-quarantine. Il est possible de préciser la génération ou non des handlers par défaut. 

<table>
<tr>
<th>Attribut</th><th>Valeurs</th><th>Optionnel</th><th>Description</th></tr>
<tr>
<td> delete </td>
<td> true/false </td>
<td> oui </td>
<td> Generation ou non du handler delete </td>
</tr>
<tr>
<td> update </td>
<td> true/false </td>
<td> oui </td>
<td> Generation ou non du handler update </td>
</tr>
</table>

Exemple : Dans ce cas, le handler delete n'est pas généré (mais le handler update oui). 
```
<user-quarantine name="com.agf.QUserIssuer" 
                 table="Q_AP_USER_ISSUER" 
                 delete="false"/>
```
