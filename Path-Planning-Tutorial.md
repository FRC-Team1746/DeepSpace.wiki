# Path Planning Tutorial
The following page is a tutorial on how to use Path Planning found in the 1746 codebase this year. The purpose of this is to teach other programmers in the team on how to utilize the interface, but anyone interested can follow and use this tutorial to use Path Planning in their own codebases.  

## Generating Paths 

To generate paths, either access OttoPathCreator.java or create a class extending AbstractOttoPathCreator and add arcs in the same format as getConfigArcs():

    private List<OttoPath> getConfigArcs() {
        OttoPath distanceScaling = new OttoPath(config, "DistanceScaling");
        distanceScaling.addWaypoint(new Waypoint(2, 13.5, 0, 0, 0));
        distanceScaling.addWaypointRelative(3, 0, 0, 0, 3);

        OttoPath turnScaling = new OttoPath(config, "TurnScaling");
        turnScaling.addWaypoint(new Waypoint(2, 13.5, 0, 0, 0));
        turnScaling.addWaypointRelative(3, 3, 89.99, 0, 3);

        OttoPath speedScaling = new OttoPath(config, "SpeedScaling");
        speedScaling.addWaypoint(new Waypoint(2, 13.5, 0, 0, 0));
        speedScaling.addWaypointRelative(3, 3, 89.99, 1, 3);
        speedScaling.addWaypointRelative(-3, 3, 89.99, 0, 1);

        return asList(distanceScaling, turnScaling, speedScaling);
    }



