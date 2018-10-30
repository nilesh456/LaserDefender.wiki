

// here the concept of spawning a multiple enemy under a single path of the one wave which defines how many enemy can come along in a single wave.
// spawning of enemy requires certain amount of time to be spawned. And when we get to our last enemy we want to spawn our next wave.
// here we don't need a gizillions of wave we just need some wave and then just reapeat that wave again.
// for each of these we need a coroutine. So when we are spawning all the waves we need to start with the first wave and then wait for certain amount of time.
// how long we wait? we wait untill all of our enemy in a wave will be spawned and then we go on the next one.
// these is the one big loop and within itself we have a loof in which we go through all of the enemy.

 --- // in (EnemySpawner.cs)

[SerializeField] List<WaveConfig> WaveConfig ;                 // add the waves in the inspector panel
int startingWave = 0;

in start method
var currentWave = waveConfig[startingWave];                // we need our current wave
                                                           // we need to start the waveconfig index in our starting wave.
// we need to start our corotine.
//when an enemy is crearted it need some path to follow and then we gave him the path to follow ie his (currentwave)

StartCoroutine(SpawnAllEnemiesInWave(currentWave));

// when anything call SpawnAllEnemiesInWave we need to know the detail of the wave we are taking about.
// to specify that we need (WaveConfig waveConfig) 

private IEnumerator SpawnAllEnemiesInWave(WaveConfig waveConfig)
{
 for (int enemyCount = 0; enemyCount < waveConfig.GetNumberOfEnemies(); enemyCount++)           // to repeat the no.of enemies 
 {
  Instantiate (
  	waveConfig.GetEnemyPrefab(),                              // we need to know what we want to instantiate. So from waveConfig.cs we have made a GetEnemyPrefab which returns the enemy in our game sence.
  	waveConfig.GetWayPoints()[0].transform.position,          // we need to know where to drop the enemy at the start of the game. so in WaveConfig.cs we have made a GetWayPoints which indicates the position or the path to be followed by the enemy.
  	Quanternion.identity);                                    // we need to have a index which indicates which path our enemy will going to follow. and we want a particular  position
                                                                  // rotation

  // now we need to wait for some time so that the all enemy on first wave will be spawned and then we will continue with our nxt wave and so on

  yield return new WaitForSeconds(waveConfig.GetTimeBetweenSpawns()); 
 }
}