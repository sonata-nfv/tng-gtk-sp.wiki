This page describes the design of the cacheing mechanisms implemented in the 5GTANGO platforms.

# Context

The 5GTANGO service platform has a number of data enrichment requests, with which the requested data is enriched.

This implies at least one more request to the server micro-service, which might hit performance hard. We therefore designed a cacheing strategy to minimize that impact.

