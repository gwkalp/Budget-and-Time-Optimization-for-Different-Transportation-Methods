# Route Planner for İzmit Public Transport

A Java desktop app that finds a route between two points in İzmit using buses, trams and taxis, and compares the options by cost and travel time. The fare depends on the passenger type and payment method.

## Features

- **Route options:** cheapest route, fastest route, and taxi only, shown side by side with distance, time and fare
- **Transport network:** bus and tram stops with travel times, distances and fares between them, plus transfer points between bus and tram (with transfer time and fee). The network is loaded from `veriseti.json`.
- **Taxi:** opening fee plus a per-km rate. To get from the start point to the nearest stop, the app chooses between walking and a taxi.
- **Passenger types:** general, student and senior, each with its own fare
- **Payment methods:** Kentkart (city transit card), cash or credit card, each with a balance or limit the user enters
- **Map:** stops and the chosen route drawn on an OpenStreetMap view (JXMapViewer)

## Design

- `Yolcu` (passenger) with `Genel`, `Ogrenci` and `Yasli` subclasses
- `OdemeYontemleri` (payment methods) with `KentKart`, `Nakit` and `KrediKarti`
- `Arac` (vehicle) with `Otobus`, `Tramvay` and `Taksi`
- `Durak` (stop), `NextStop` and `Durak.Transfer` model the graph; `VeriSetiOkuma` reads it from JSON with Gson
- `MesafeHesaplama` calculates distances from coordinates

## Run

Open the project in NetBeans (the jars are in `lib/`) and run it.

> **Note:** the repository currently has the Swing UI sources (`src/arayuz/`) and the compiled backend classes (`bin/`), but not the backend `.java` sources.

## Stack

Java · Swing · Gson · JXMapViewer2 (OpenStreetMap)
