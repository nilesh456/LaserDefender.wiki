
// here we will create Spawnallwaves couroutine that will allow us to spawn multiple waves.
// and those waves will have diiferent enemies and different paths.
// we are going to do some coroutine inception(which means doing coroutine within coroutine.)
// in our early coroutine we have done making spawnallenemyinwaves ()
// here we are looking for creating spawnallwaves () and within it we have a concept of hooking up at the inspector
// which will tells us about which wave and within our coroutine the yield condition we will have to finish another coroutine.

in (EnemySpawner.cs) 

[SearializeField] int startingWave = 0 ;

we are creating a 
in start method 

StartCoroutine(SpawnAllWaves());

private IEnumerator SpawnAllWaves ()
{
  for (int waveIndex = startingWave; waveIndex < waveConfig.count; waveIndex++)           // as we are incrementing the 
                                                                                             index as we go along. And 
                                                                                             start that of as 
                                                                                             startingWave.
                                                             // which will change the concept of our currentWave. 
                                                            // And the condition we need to check is the list type of 
                                                               waveConfig and we are looking for count to see how many 
                                                               items are there in our list.
  {
    // here we are going to shift our currentWave content.
    var currentWave = waveConfig[waveIndex];
    yield return StartCoroutine (SpawnAllEnemyWave(currentwave));              // here we are gooing to use the concept of 
                                                                                  inception. 
                                                                               // which waveConfig we are giving to our SpawnAllEnemyWave() is the current wave
                                                                               // what is a currentWave it is whatever we 
                                                                                  have incremented as part of our for loop
                                                                               // where do we start off is the startingWave which is 0
  }
}