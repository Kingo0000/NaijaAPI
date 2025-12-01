# NaijaAPI

A collective list of free and commercial APIs for use in software and web development, focused on Nigerian services, data, and infrastructure.

This is a curated collection of APIs related to Nigeria - from payment processing and banking to geographic data, identity verification, and cultural information. Whether you're building fintech applications, e-commerce platforms, or data analysis tools, this repository aims to be your go-to resource for Nigerian APIs.


## Table of Contents

- [Banking & Finance](#banking--finance)
- [Payment Processors](#payment-processors)
- [Geographic & Location Data](#geographic--location-data)
- [Identity Verification & KYC](#identity-verification--kyc)
- [Food & Nutrition](#food--nutrition)
- [Telecommunications & Airtime](#telecommunications--airtime)
- [Currency Exchange](#currency-exchange)
- [Cryptocurrency](#cryptocurrency)
- [News & Media](#news--media)
- [Education](#education)
- [Weather](#weather)
- [Electoral & Government](#electoral--government)
- [Bill Payments](#bill-payments)


## APIs

### Banking & Finance

| API | Description | Auth | HTTPS | Status |
|-----|-------------|------|-------|--------|
| [Nigerian Banks API](https://nigerianbanks.xyz) | Provides bank names, codes, logos, and slugs for all Nigerian banks | None | Yes | Active |
| [Open Banking Nigeria](https://apis.openbanking.ng/) | CBN-compliant open banking API standards for data sharing across Nigerian banking system | OAuth | Yes | Active |
| [Okra](https://okra.ng/) | Financial data aggregation - connects to all Nigerian banks for KYC, payments, account verification | API Key | Yes | Active |


### Payment Processors

| API | Description | Auth | HTTPS | Fees | Status |
|-----|-------------|------|-------|------|--------|
| [Paystack](https://paystack.com/docs/api/) | Payment gateway for cards, bank transfers, USSD, mobile money | Secret Key | Yes | 1.5% + ₦100 (local), 3.9% + ₦100 (intl) | Active |
| [Flutterwave](https://developer.flutterwave.com/) | Multi-currency payment processing, bill payments (20+ currencies, 150+ countries) | Secret Key | Yes | 1.4% local (max ₦2000), 3.8% intl | Active |
| [Interswitch](https://www.interswitchgroup.com/) | Payment processing, bill payments via Quickteller Business | API Key | Yes | 1.5% local (max ₦2000), 3.8% intl | Active |
| [Korapay](https://developers.korapay.com/) | Payment processing, identity verification, currency exchange | API Key | Yes | 1.5% local, 3.5% intl | Active |
| [Monnify](https://monnify.com/) | Virtual accounts, payment processing, BVN/NIN verification | API Key | Yes | Variable | Active |
| [Squad](https://squadco.com/) | Payment processing by GTCO | API Key | Yes | Variable | Active |
| [Remita](https://www.remita.net/) | Payment processing, bill payments | API Key | Yes | Variable | Active |
| [SeerBit](https://seerbit.com/) | Payment processing | API Key | Yes | Variable | Active |
| [BudPay](https://devs.budpay.com/) | Payment processing, bank list API, bill payments | Bearer Token | Yes | Variable | Active |
| [VelvPay](https://velvpay.com/) | Payment processing for Nigerian telcos | API Key | Yes | Variable | Active |


### Geographic & Location Data

| API | Description | Auth | HTTPS | Status |
|-----|-------------|------|-------|--------|
| [States and Cities API](http://states-and-cities.com/api/v1/) | Nigerian states, LGAs, cities with coordinates and capitals | None | No | Active |
| [NGA States LGA API](https://nga-states-lga.onrender.com/) | All Nigerian states and local governments | None | Yes | Active |
| [Nigeria GeoJSON Data](https://github.com/temikeezy/nigeria-geojson-data/) | 36 states + FCT, 774 LGAs, 8,800+ wards with lat/long coordinates | None | Yes | Active |
| [geo-ng](https://www.npmjs.com/package/geo-ng) | NPM package for states, LGAs, and sub-areas data | None | N/A | Active |
| [naijaLGA-API](https://github.com/favourdev1/naijaLGA-API) | States and LGAs with population and coordinates | None | Yes | Active |
| [Nigeria State, Town & LGA API](https://nigeria-states-towns-lgas.onrender.com/api) | States, towns, LGAs, languages, hospitals, airports, universities, polytechnics | None | Yes | Active |


### Identity Verification & KYC

| API | Description | Auth | HTTPS | Status |
|-----|-------------|------|-------|--------|
| [CheckMyNINBVN](https://checkmyninbvn.com.ng/api/) | BVN and NIN verification, demographic matching | API Key | Yes | Active |
| [Smile ID](https://usesmileid.com/) | NIN, BVN, Driver's License, Passport, Voter's Card verification (132M+ records) | API Key | Yes | Active |
| [YouVerify](https://doc.youverify.co/) | BVN, NIN, vNIN, Driver's License, Passport, PVC verification | API Key | Yes | Active |
| [Dojah](https://dojah.io/) | BVN, NIN, phone, document verification with no-code tools | API Key | Yes | Active |
| [IdentityPass](https://developer.myidentitypass.com/) | BVN, NIN, phone mashup verification, facial comparison | API Key | Yes | Active |


### Food & Nutrition

| API | Description | Auth | HTTPS | Status |
|-----|-------------|------|-------|--------|
| [Nigerian Foods API](https://nigerianfoods.herokuapp.com/api/) | Nutritional information for Nigerian foods (9 categories: rice, soups, beans, meat, yam, cassava, snacks, beverages) | None | Yes | Active |
| [NIFODA](https://github.com/samdoghor/ng-food-api) | Nigerian Food Database API - ingredients, nutrition, cooking instructions | API Key | Yes | Active |


### Telecommunications & Airtime

| API | Description | Auth | HTTPS | Status |
|-----|-------------|------|-------|--------|
| [Reloadly](https://www.reloadly.com/) | Airtime and data top-ups for MTN, Glo, Airtel, 9mobile | API Key | Yes | Active |
| [Cowriesys](https://api.cowriesys.com/) | High-performance airtime/data top-up for all Nigerian networks | Client ID + Signature | Yes | Active |
| [Kashgain](https://kashgain.com/) | Airtime recharge for MTN, Airtel, Glo, 9mobile | API Key | Yes | Active |
| [eBills Africa](https://ebills.africa/api/) | Airtime, data, cable TV, electricity, betting, ePin printing | Bearer Token | Yes | Active |


### Currency Exchange

| API | Description | Auth | HTTPS | Status |
|-----|-------------|------|-------|--------|
| [Naira Exchange Rates API](http://nairaexchangerate.herokuapp.com/) | CBN, Bureau De Change, Bank, Western Union, MoneyGram exchange rates against Naira | API Token | No | Active |
| [Nexrates](https://github.com/hkmshb/nexrates) | Naira exchange rates from CBN (historical data since 2001) | None | Yes | Active |


### Cryptocurrency

| API | Description | Auth | HTTPS | Status |
|-----|-------------|------|-------|--------|
| [Busha](https://api.busha.co/) | SEC-licensed crypto exchange (BTC, ETH, USDT to NGN) | Bearer Token | Yes | Active |
| [Quidax](https://www.quidax.com/) | SEC-approved crypto exchange with Naira support | API Key | Yes | Active |
| [Yellow Card](https://yellowcard.io/) | Stablecoin on/off ramp (USDT, USDC, PYUSD) to NGN | API Key | Yes | Active |
| [NairaEx](https://nairaex.com/) | Bitcoin P2P trading platform | Required | Yes | Active |


### News & Media

| API | Description | Auth | HTTPS | Status |
|-----|-------------|------|-------|--------|
| [World News API](https://worldnewsapi.com/docs/news-sources/nigeria-news-api/) | 65 Nigerian news sources, 1,026+ daily news items | API Key | Yes | Active |
| [Vanguard RSS](https://www.vanguardngr.com/feed/) | Vanguard newspaper RSS feed | None | Yes | Active |
| [Guardian RSS](https://guardian.ng/feed/) | Guardian Nigeria RSS feed | None | Yes | Active |
| [Premium Times RSS](https://www.premiumtimesng.com/feed) | Premium Times RSS feed | None | Yes | Active |
| [Punch RSS](https://punchng.com/feed/) | Punch newspaper RSS feed | None | Yes | Active |


### Education

| API | Description | Auth | HTTPS | Status |
|-----|-------------|------|-------|--------|
| [Nigerian Institutions](https://www.npmjs.com/package/nigerian-institutions) | Searchable list of federal/state/private universities, polytechnics, colleges | None | N/A | Active |
| [Nigerian University API](https://github.com/favourdev1/Nigerian-University-Api) | Comprehensive university data by name, abbreviation, city, state | None | Yes | Active |


### Weather

| API | Description | Auth | HTTPS | Status |
|-----|-------------|------|-------|--------|
| [NiMet Weather API](https://nimet.gov.ng/weatherapi) | Official Nigerian Meteorological Agency weather data | API Key | Yes | Active |
| [Meteosource Nigeria](https://www.meteosource.com/) | Hyperlocal weather for Nigerian cities (Lagos, Abuja, etc.) | API Key | Yes | Active |


### Electoral & Government

| API | Description | Auth | HTTPS | Status |
|-----|-------------|------|-------|--------|
| [INEC Election Results](https://www.inecelectionresults.ng/) | Official election results viewing platform | None | Yes | Active |
| [INEC CVR Portal](https://cvr.inecnigeria.org/) | Voter registration, PVC status checking | Required | Yes | Active |


### Bill Payments

Bill payment capabilities are integrated into several payment processors listed above, including:

- Electricity (EEDC, EKEDC, IKEDC, and other DISCOs)
- Cable TV (DStv, GOtv, Startimes)
- Internet subscriptions
- Betting account funding

Refer to Flutterwave, eBills Africa, BudPay, and other payment processor APIs for bill payment functionality.


## Contributing

We welcome contributions! If you know of a Nigerian API that should be included, please read our [Contributing Guidelines](CONTRIBUTING.md) and submit a pull request.


## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.


## Disclaimer

This list is provided for informational purposes only. API availability, pricing, and terms of service may change. Always refer to the official documentation of each API provider for the most current information. The maintainers of this repository are not responsible for any issues arising from the use of these APIs.


## Acknowledgments

Inspired by the excellent [public-apis/public-apis](https://github.com/public-apis/public-apis) repository.

Special thanks to all the Nigerian developers and companies building these APIs and contributing to the growth of Nigeria's tech ecosystem.