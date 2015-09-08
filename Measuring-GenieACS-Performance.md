The most important metric to measure is the number of TR-069 sessions completed in a given period of time. Response time for individual requests is irrelevant because we're mostly concerned about throughput. Ideally you want to test that by spawning a number of virtual CPEs using the CPE simulator. A few notes:

- Edit the simulator source code to specify the number of devices to spawn and the inform interval.

- You can spawn a 1000 devices at 10 minute inform interval or a 100 devices at 1 minute inform interval. The results should be identical, unless;

- you need to test for database memory bottleneck. For that you may want to test using a DB server with small amount of memory and calculate your actual memory requirements based on that.

- Not all sessions are equal. For better simulation, make sure your presets are setup in the test environment similar to what you'd have in production. Divide the times in your presets (e.g. parameter refresh rate) by the same value you use to divide the inform interval. For example, if you expect to have 100k devices at 100 minutes inform interval, you can test server performance using 1000 CPE simulators at 1 minute inform interval. Make sure the times in your presets are divided by 100 as well.

- The first time the CPE connects to the ACS, the ACS fetches all device parameters and that's a heavy process. So make sure you do your measures after all devices have been fully registered. You'll probably need to spawn the simulators in batches (e.g. 100 at a time).
