A list of all the data that we need to serialise and store (using singletons). This is a crucial aspect of the architecture as there are so many systems that need to be updated harmoniously when things happen in the game. 

### Persistent data:
* Player money
* Player jobs/job stats

### Non-persistent data:
* The time of day? - players cannot save their progress midway through a day (similar to Stardew), so there's no need to store this. We can store it as a static member.

