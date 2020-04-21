# Conceptual structure of the simulation from the point of view of interfacing data to it

Entities:
* _individuals_ - these belong to households and move around the 2D space according to their allocated schedules
* _households_ - households are at a location and have individuals as members (who sleep there at night)
* _kinds of places_ - work, home, leisure, school etc., where people go to (ATM only home and work)
* _places_ - instances with a location and kind of place
* _kinds-of-trips_ - work, shopping, going for a walk, school, ...?
* _trips_ - will be needed if travelling on public transport (bus, train, plane) made of (travel) events
* _event_ - an agent moving from place to place