// as we are moving the pointer to play area we can see the position but it is not the position after we select anyother thing form hirarchy.
// so to set the position even after selecting the anyother hirarchy we know where the position is.
// we use a funtion of (position.cs)

    void OnDrawGizmos ()

// gizmos are something which are attached to our object that are shown in the editor but are actually not present in the game itself.
// just like the waypoints they are not visible in the game area but the attachment to it follows the path of the waypoints. Is just the work of the gizmos.
// the thing which we want to see as a editor but not want other to see it in the gamearea.

   Gizmos.DrawWireSphere (transform.position, 1);      // center of the gizmos is the origin of the where it will apper on the editiorscreen.
                                                       // the radius of the sphere. 

// we have set the path for the enemy to move .now we have to make the enemy to move on the path(Gizmos) we have created for them to move.
// here we use the foreach() which says we have to do particular thing for our transform.
// we have make our transform to go over ever child. to do that we use foreach().
// so our child in this transform is also going to transform.
// for every item in our collection(Transform) is going to have a loop over it. 

in (enemyspawner.cs)

foreach(Transform child in transform)
{
  GameObject enemy = Instantiate(enemyPrefab, child.transform.position, Quaternion.identity) as GameObject;               // as we want to spawn our enemy to every position of the child.
                                                                                                                           
  enemy.transform.parent = child;    //parent of the enemy will be the EnemySpwaner attached to enemy formation.
                                     //so here the enemy will be act as the child member of the position.
                                     //whhich will also act as the child member for the Enemyformation.  
                                     //beacuse this is called from the EnemyFormation not the position.
} 