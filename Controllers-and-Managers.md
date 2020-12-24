# Controllers

Controllers are the classes that deserialize the requests and then pass them to the managers. Each controller is its own Java class. The proxy endpoint one is the entry point of the API and takes the route on the URL and routes it to the right controller. The controller then checks to make sure all required keys are there. If there are any objects in the request (such as a Workout object) it is deserialized before all data is passed to the manager.

The controllers catch any exception thrown by the managers and return an appropriate response.

# Managers

Managers are where the magic takes place. All of the CRUD operations/business logic takes place here. Each manager has its dependencies taken care of by Dagger. Not really much to explain here since all of the managers have their own javadocs explaining what goes on in them.