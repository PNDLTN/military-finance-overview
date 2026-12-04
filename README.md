# Military Finance

A planning product for service members: military pay, allowances, career path, housing, and net worth. It is being built to grow beyond a single local install. This repository is a public description of the product. It is not the app, not a login, and it contains no one’s financial records and no LES files.

## Direction

The current build is a working app. The product is meant to become something a service member can use without running it only on their own machine. User records stay the user’s: export and delete are part of the design, and no user financial records are published here.

## What it does

- **Pay and allowances.** Looks up published military basic pay, BAS, and BAH from official tables. BAH uses duty ZIP and with/without dependents. An LES PDF can be parsed for the text on that statement. No LES is kept in this repository.
- **Career path.** Compares staying in, separating, or going to school. Retirement date, creditable years, and pay-table longevity are separate inputs. Optional planned promotions, post-retirement work, and a tax adjustment that treats BAH, BAS, and CONUS COLA as untaxed.
- **VA disability.** Uses the published VA compensation rate table, with rating and dependents as inputs.
- **Housing.** Rent versus buy, including a price path, local tax, and VA funding fee. A public listing can be pasted to fill only the facts that page states.
- **Net worth, budget, and portfolio.** User entries. Pinning a career path can feed that path’s tax-adjusted cash into the projection. A buildings view tracks houses and multifamily units.

## Stack

TypeScript and React, Vite. Official tables used as references include DFAS basic pay and BAS, DTMO BAH, and VA compensation rates.

## Status

Active product in development. Not yet offered as a hosted public service.
