 
// creating a waypoint to move our enemy. it is simply put in a point or track we need to create to move our enemy.
//for that we need to create a list (list - is very much similar to array which stores a values of particular array in particular position.)
//big diiference b/w array and lsit is (list - is dynamically sized and array - is fixed size.) 
 
craeting the enemy waypoint.
[SerializeField] List<Transform> waypoints;       //(Transform is used to keep a track of a waypoint created in the play area)
						  // as now enemy knows where to move in the play area.
// now we know the path fo enemy to move (movement for enemy.)
// for that we need three things -current position of enemy -target (where is the waypoint created in the play area) -maxDistanceDelta (how fast to go)

[SerializeField] float moveSpeed = 2f;
int waypointIndex = 0;

// we have to know from where we have to start moving in play area
// so in start method 
transform.position = waypoints[waypointIndex].transform.position;   

//we have to check if we have reached our waypoints or not.
//in update method move();

private void move ()
{
 if (waypointIndex <= waypoints.Count - 1)                // count is used for the list
                                                         // - 1 (this will continue unless we are above or beyond our waypoints or near to it)
 {
   var targetPosition = waypoints [waypointIndex].transform.positon;
   var movementThisFrame = moveSpeed * Time.deltaTime;
   transform.position = vector2.MoveTowards(tarnsform.position, targetPosition, movementThisFrame);


  //as we have have reached out first waypoint we need to increment our waypoint to move the enemy to next position
  if (transform.position == targetPosition)
  {
    waypointIndex++;
  }

 }
  //as we reached our last waypoint now we need to destroy the enemy from the screen 
  else 
  {
    Destroy(gameObject);
  }
}