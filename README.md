# Shared E-Bike Demand Analysis and Station Siting

An interactive spatial-analysis project completed in the AI and Big Data area of the Seventh XJTLU External Mentor Research or Practice Project (March–December 2026).

## Project purpose

This project explored how station-level demand, temporal usage patterns and nearby points of interest can support shared e-bike station deployment and capacity-planning discussions. The work focused on an exploratory case area and was completed as an industry-mentored university project.

## Interactive map

Open `index.html` after GitHub Pages is enabled. The dashboard includes an interactive map with offline map tiles, so the base map does not depend on an external map service.

You can:

- Toggle demand heat maps, high-, medium- and low-demand station layers, candidate-site layers and relationship lines.
- Click an existing station to open a detailed pop-up containing its average demand, peak demand, heuristic initial capacity suggestion, station scale, demand tier and number of nearby points of interest within 500 metres.
- Click a candidate site to inspect its composite score, priority tier, nearby-station context, distance to the nearest existing station and a heuristic capacity suggestion.
- Use fullscreen, minimap, measurement and coordinate-display controls to explore the spatial context.

Chinese station names are retained in the map because they are original source identifiers. Interface labels and explanatory text are shown in English.

## Analysis summary

The station-level dataset used in the visualisation contains 322 analysed stations, classified into 8 high-demand, 94 medium-demand and 220 low-demand stations. Demand tiers are exploratory groupings based on the project dataset and are intended to support planning discussion rather than represent a production decision rule.

## My contribution

- Organised station-level demand and spatial information for analysis.
- Contributed to demand-tier profiling and station-siting analysis.
- Produced the interactive visualisation used to communicate the exploratory findings.

## Data and reproducibility note

This public repository is a portfolio presentation. It intentionally excludes raw trip records, internal source data, model weights, production code and confidential materials. Capacity figures and candidate sites are exploratory heuristics and require operational and on-site validation before any implementation.
