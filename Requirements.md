## Requirements Raw
* PrenotazioneFermata
* getPercorsoById
* GetFermateByPosition
* AccettaPropostaPercorsoUtente
* AccettaPropostaPercorsoConducente
* CalcoloPrezzoPercorso
* CancellaPrenotazione

## User Stories
* As a user, I want to book a stop and accept a proposed route, if available, to have a faster trip than fixed routes without taking my personal vehicle.
* As a user, I want to obtain available stops in a particular location, so that I can choose the most convenient one for my route.
* As a driver, I want to be able to accept a route proposal calculated by the system, so that I can organize my breaks and my work.
* As a user, I want to be able to cancel a stop reservation so that I can make any changes to my travel plan.
* As a user, I want to see the bus route assigned to my reservation, so that i can get a better understanding of the route to plan my next moves.
## Functional Requirements
* The system should send a booking confirmation to the user and driver
* The system must be able to search and retrieve the path corresponding to the specified ID
* The system must be able to search for stops near the location specified by the user
* The system must notify users to indicate acceptance of the route
* The system must recalculate the route if a reservation is canceled or not accepted
* The system must be able to calculate the route price based on the associated distance, time, and fare data

