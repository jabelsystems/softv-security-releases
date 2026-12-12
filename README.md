# Softv & ei! México · Security Services — versiones

Repositorio público **solo de instaladores firmados** (el código es privado).

## Descargar
**Instalador más reciente:** [descargar/SoftvSecurityServices_Setup.exe](https://raw.githubusercontent.com/jabelsystems/softv-security-releases/main/descargar/SoftvSecurityServices_Setup.exe)

Windows Server 2012 o superior, 64 bits. Doble clic y siga los pasos (pide administrador).

## Cómo se actualizan los servidores
El programa revisa `estable/latest.json` y solo instala versiones cuya firma coincida con la llave
pública incrustada en el programa (`clave_publica.pem`). Cada versión publica su huella SHA-256 en
`versiones/<versión>/act<N>/SHA256SUMS.txt`.

> Windows puede mostrar "editor desconocido" (SmartScreen) porque el instalador aún no tiene certificado
> de firma de código: elija *Más información → Ejecutar de todas formas*. Verifique la huella SHA-256 si lo desea.
