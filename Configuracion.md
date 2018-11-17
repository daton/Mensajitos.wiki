## Configuraciones básicas

Excluímos las licencias 
```
packagingOptions {
        exclude 'META-INF/ASL2.0'
        exclude 'META-INF/LICENSE'
        exclude 'META-INF/license.txt'
        exclude 'META-INF/NOTICE'
        exclude 'META-INF/notice.txt'
    }
```
Agregamos las dependencias
```
    implementation 'org.springframework.android:spring-android-rest-template:2.0.0.M3'
    implementation 'com.fasterxml.jackson.core:jackson-databind:2.3.2'

```

Agregamos permiso de internet
```
<uses-permission android:name="android.permission.INTERNET"/>

```
