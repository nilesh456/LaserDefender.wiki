// creating a waveconfig scriptable object.
each enemy wave has some data in it like
	-enemy type
	-speed
	-number of spawn
	-spawn rate 

 first of all we need to know where our all info are being kept
 change the monobehaviour to a ScriptableObject.
 in this we need to create a assetmenu.
 
 [SerializeField] GameObject enemyPrefab;
 [SerializeField] GameObject pathPrefab;
 [SerializeField] float timeBetweenSpawns = 0.5f;
 [SerializeField] float spawnRandomFactor = 0.3f;
 [SerializeField] int numberOfEnemies = 10; 
 [SerializeField] float moveSpeed = 2f;


//now we craete a method so that is can be accessed by others also.
public GameObject GetEnemyPrefab () { return enemyPrefab; }
public GameObject  GetPathPrefab() { return pathPrefab; }
public float  GetTimeBetweenSpawns() { return timeBetweenSpawns; }
public float  GetSpawnRandomFactor() { return spawnRandomFactor; }
public int  GetNumberOfEnemies() { return nunmbeOfEnemies; }
public float  GetMoveSpeed() { return moveSpeed; }


//we have to return the waypoints not the pathprefab 
//as now we have to return the waypoints everytime a enemy start to move 
//so that we have to create a List of type transform

public List<Transform> GetWaypoints ()
{
  var waveWaypoints = new List<Transform>();       //as we are returning the list of transform so we need to create a new list of transform.

  // here we use the concept of foreach loop.
  //(foreach)foreach waypoints do a particular things
  // in this we have to describe the type is. (tranform)
  // and then we give it a var name. (child - beacuse we have to access the waypoints which is the child of the path.) 
  // still we have to connect the pathprefab to our scriptable object. (in pathPrefab)
  // we are particularly instrested in tansform.

 foreach(Transform child in pathPrefab.transform)
 {
   // we can add things to the list by add method.
   waveWaypoints.Add(child);
 }

  return waveWaypoints;                //as now we are not returning the pathprefab anymore.
}

// make it working we ahve to go through the EnemyPathing.cs 
[SerializeField] WaveConfig waveConfig;  // connecting the WaveConfig class to this class.

//we dont have to drag each of the waypoints now.
// within our start method 
waypoints = waveConfig.GetWaypoints();