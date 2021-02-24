# Configuración

## Autenticación vía JWT

Documento de configuración en MongoDB
```
{
    _id: 'jwt',

    clave: "QuieresVer1BienLarga?",
    ttl: 3600,
    tiempoDeGracia: 10
}
```

- **clave**: Es la clave de firma de los tokens que se emitirá
- **ttl**: El tiempo, en segundos, durante el que el token es válido.
- **tiempoDeGracia**: El tiempo de gracia, en segundos, que se otorga para validar un token.