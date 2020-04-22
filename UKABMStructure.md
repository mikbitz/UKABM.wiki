# Conceptual structure of the simulation from the point of view of interfacing data to it

Conceptual Entities (referring to the things in the RL that the simulation models):
* _kinds of individual_ - medical staff, delivery people, 
* _individuals_ - these belong to households and move around the 2D space according to their schedules
* _friend links_ - who is friends with whom
* _relative links_ - who is a relative (parents & children)
* _households_ - households are at a location and have individuals as members 
* _kinds of places_ - work, home, leisure, school etc., where people go to (ATM only home and work)
* _places_ - instances with a location and kind of place
* _kinds-of-trips_ - work, shopping, going for a walk, school etc.
* _trips_ - will be needed if travelling on public transport (bus, train, plane) made of (travel) events

Code entities (types of object in the code that model the above, but not necessarily in a 1-1 fashion):
* _model_ - the whole simulation
* _agents_ - corresponding to the individuals above
* _places_ - locations where agents can be (ATM home or work)
* _layers_ - 3D data from a geographic (GIS?) layer made of:
 * _points_ (locations on the ascii grid?) and
 * _paths_ ?
* _timetable_ - set of timed events made of:
 * _event_ - an agent moving from place to place