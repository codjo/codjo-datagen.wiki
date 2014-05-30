## Installation

### Configuration d'un module datagen
Inclusion de la définition ```datagen``` du module dans le ```pom.xml``` du projet
```xml
<build>
  <plugins>
    <plugin>
      <groupId>net.codjo.maven.mojo</groupId>
      <artifactId>maven-datagen-plugin</artifactId>
    </plugin>
  </plugins>
</build>
```

Datagen génère potientiellement 2 types d'artifacts : ```client``` et ```server```

### Faire dépendre les modules serveur et client à ce module (avec respectivement les ```classifier``` ```client``` et ```server```)

### Datagen configuration

Par défaut les déclarations sont dans le fichier ```/src/datagen/DatagenDef.xml```, les propriétés dans ```}/src/datagen/datagen.properties```.
