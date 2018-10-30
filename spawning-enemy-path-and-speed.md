// we're going to shift the movement speed and the wave configuration that has its way points.
// of the enemy and have all that information within the enemy spawning and the waves themselves.
// So the enemy is clever in knowing what path to follow without us having to go and link all of those things onto a particular enemy prefabs itself.
//this is so that we can have this particular enemy coming in at different speeds and go on different paths and not always have to go on the same path every single time.
// we need to or we can remove some of our serialise fields so we still need to have our way of conflict variable. But we don't need access to it anymore.
// So that will no longer sharp on the enemy in the inspector. And likewise this float move speed we're going to remove completely and replace it with something else.
// 

in (EnemyPathing.cs)
WaveConfig waveConfig;

// We need to access our waveConfig and need to get the speed at which the enmey will move.
// so now it's going to go into out wave config get the particular movement speed that we've set for this wave and then use that for our enemy.
in private void Move () method
{
 under if condition ()
 {
   var movementThisFrame =waveConfig.GetMoveSpeed() * Time.deltaTime;
 }
}

// Now in terms of the wave configuration to know which wave to follow so that we don't have to connect it up manually.
// we're going to add ourselves a new public method that in here has the information that we feed into our particular waypoint so you can see this is following our path.
// We need to know which path to follow and to do that we want something else to be telling us that from another script.

public void SetWaveConfig(WaveConfig waveConfig)
                                                    // In this instance we're going to set the particular thing for me so.
                                                    // it's a public method that something else can be feeding into a 
                                                       value into this script so it's a sit method if you will.
                                                    // What's the information that we need to have when this is called.
                                                    // We want to know what is the wave config that we should be following 
                                                         for this current enemy on this current path
                                                    // Well the main thing to know is that we are wanting information from 
                                                       whoever called this.
{
  this.waveConfig = waveConfig; 
                                       // What we need to do here is to set the wave config variable in this class.
                                       // we using this wave config variable in a number of spots down here to say okay 
                                          what am I following what am I heading towards.
                                      // we also have this concept of the wave config local variable to this method which 
                                         has been passed back in.
                                      // When we say this in front of way of config we're reffering to this in the class. 
                                         This in the instance variable. 
                                      // So at the top here this variable can be used throughout our entire class her 
                                          entire instance. Therefore it is this. 
                                      // wave config is referring to this particular waveconfig.   
                                      // the waveconfig that we receive when something calls the public method   
}
in (EnemySpawner.cs)

// we're going to create a new variable which will save New Enemy
// So now we're storing this new enemy each time we create an enemy.
// So we referring to this new enemy we've just created. so something within the new enemy that we're looking for get component.
// The component we're looking for is the enemy passing says the enemy passing script when we have a look
// Which waveConfig to referring to as the wave config that locally within the spawn all enemies.
// And then when we call this method it's going to pass in this wave config that we're getting from here into our enemy pathing.
// because it requires it said you have to give me this information when you are calling setwaveconfig.
// I'm going to use this information to define my own way of conflict in my particular class.

in private IEnumertor method ()
{
  in our for condition ()
  {
    var newEnemy = Instantiate(waveConfig.GetEnemyPrefab(), waveConfig.GetWaypoints()[0].transform.position, Quaternion.identity);
    newEnemy.GetComponent<EnemyPathing>().SetWaveConfig(waveConfig);
  }

}