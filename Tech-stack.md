# Tech stack

Chceme volit populární nástroje, jelikož programátoři, kteří budou aplikaci
v budoucnu rozšiřovat, je pravděpodobně budou znát. Zároveň také chceme
co nejméně komplikovat workflow a deployment, abychom zbytečně nezvyšovali
nároky na programátory, kteří budou aplikaci v budoucnu rozšiřovat.

Aplikace nebude náročná na výkon, proto si vystačíme s client-side renderingem.

## Frontend

- **HTML**
- **CSS** (Budeme psát malé množství CSS, takže nebudeme používat žadný CSS preprocessor.)
- **CSS Framework Bootstrap**
- **JavaScript** (Jediná rozumná volba pro programování logiky pro frontend. Využijeme toho, že programátor,
  který bude v budoucnu aplikaci rozšiřovat, musí znát JavaScript pro vývoj frontendu, a proto jej použijeme i pro backend)
  - **TypeScript** (Zkomplikuje workflow a deployment, ale pomůže odhalit chyby v kódu.)
- **React**
- **[React i18n](https://github.com/i18next/react-i18next)** (V budoucnu lze využít pro internacionalizaci)

## Backend

- **JavaScript/TypeScript**
- **NodeJS**
- **ExpressJS**
- **Docker**
- **PostgreSQL** (Relační databáze je vhodná pro naše účely. Navíc jsou relační databáze a SQL populárnější než ostatní typy databází a jejich dotazovací jazyky.)
- **[KeyCloak](https://www.keycloak.org/)** (management uživatelů)
- **[express-session](https://www.npmjs.com/package/express-session)** (session management)
- **nginx**
