# Parkin’go

**Find a better spot.**

Parkin’go is a parking app concept for Miami in a Vice City look. You find a garage on a neon map from Brickell to Miami Beach, reserve a numbered bay, follow the route, check in with a QR pass, extend your time and review every receipt. The design started in Figma as a Toronto flow priced in Canadian dollars; this build adapts it to Miami in English, Spanish and Portuguese and grows it into a full account app.

**[Open the case study and prototype](https://www.wendelfreitas.com/parkingo/)** · **[Open the bare prototype](https://www.wendelfreitas.com/parkingo/app/)**

![Parkin’go screens](docs/cover.jpg)

## My role

I'm an e-commerce and growth marketer, not a developer. I own the idea, the flows and the look, and I direct Claude to write the code. That gets a concept from a brief to something people can tap on while it is still cheap to change.

| | |
|---|---|
| **My role** | Product concept, UX flows, art direction and copy |
| **Started from** | Figma wireframes: a Toronto flow priced in Canadian dollars |
| **How it was built** | I briefed, reviewed and directed. Claude wrote the code |
| **Languages** | English, Spanish and Portuguese |
| **Status** | Interactive prototype with sample data |

**What this project shows:** A Figma flow became a full reserve, park and pay journey, relocalised for a new market in three languages.

## Screens

| Explore | Search | Spot details | Choose a bay | Route |
|---|---|---|---|---|
| ![](docs/thumbs/09-explore.jpg) | ![](docs/thumbs/10-search.jpg) | ![](docs/thumbs/11-spot.jpg) | ![](docs/thumbs/12-bay.jpg) | ![](docs/thumbs/13-route.jpg) |
| **Check-in** | **Live session** | **Extend** | **Activity** | **Statistics** |
| ![](docs/thumbs/17-checkin.jpg) | ![](docs/thumbs/18-session.jpg) | ![](docs/thumbs/19-extend.jpg) | ![](docs/thumbs/21-activity.jpg) | ![](docs/thumbs/23-statistics.jpg) |

## What works in the prototype

- **Setup:** welcome, sign-in options, email sign-in, license plate, payment card, vehicle type and a vehicle summary, all with prefilled demo data.
- **Explore:** illustrative map of Brickell, Wynwood, Miami Beach and Biscayne Bay with a price on each pin, the closest garage and a favorites heart.
- **Search:** type a name or filter by Favorites, Covered or EV charging. The list updates as you type. Hours are checked against Eastern time, and a closed garage cannot be reserved.
- **Reserve:** spot details, a bay picker with taken bays dimmed, a route, driving directions you can step through, a trip that moves along the route and an arrival screen with the bay number.
- **Session:** a QR pass, a live countdown on Explore and Activity, extensions of 30 or 60 minutes with the extra cost, and a check-out with a star rating.
- **Account:** activity with receipts, statistics for today, week or month as a chart or a table, and a profile with vehicle, payment, favorites and language.
- English, Spanish and Portuguese, switchable from Profile or by the parent page.

On a phone the app runs full screen. On desktop it sits in a phone frame. All state lives in memory and resets on reload.

## Demo data and credits

Everything is sample data and nothing is saved or sent. Parkin’go is not a real parking service. The five garages are invented; the streets and neighborhoods are real. The map is an illustration, not to scale. The QR code opens the case study.

Photos are from [Unsplash](https://unsplash.com): cars by Erik Mclean (hatchback), Freddy G (SUV), Daniil Velychko (motorcycle) and Rana Singh (pickup); the profile portrait by Ryan Hoffman; garages and places by Lai Man Nung (Brickell), Matt Alaniz (Bayfront), Jairo Gonzalez (Wynwood), Hector Falcon (Design District) and Zoshua Colah (Lincoln Road); sunset, palms and skyline images by Felipe Simo, Sergio Arteaga, Brice Cooper, Denys Kostyuchenko, Alin Gavriliuc and Blake Connally. None of the places is a Parkin’go garage, and the profile is an invented demo driver.

## For developers

File map, URL options, build steps and deploy notes are in [`docs/DEVELOPMENT.md`](docs/DEVELOPMENT.md).

---

**Wendel de Freitas** · E-commerce Director and growth marketer in Miami. 10+ years scaling DTC brands across the US, Europe, the Middle East and LATAM. I design and direct products like this one and build them with Claude.

[Portfolio](https://www.wendelfreitas.com) · [All case studies](https://www.wendelfreitas.com/cases) · [LinkedIn](https://www.linkedin.com/in/wendel-de-freitas/)
