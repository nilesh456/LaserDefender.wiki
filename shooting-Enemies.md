
// in this we are going to make our laser to do damage when ever it hit the enemy. 
// to do that we need to add a kinematic rigidbody trigger to our enemyprefab.
// that will crate an event whenever collided with by the projectile itself.
// whenever the trigger is entered the enemy will take damage according to  projectile components.
// for that we are creating a projectile script that has public damage field which the laser causes the damage.
create a script (EnemyBehaviour.cs) attached to enemy
// we don't need a start and update method in that.

void OnTriggerEnter2D(Collider2D collider)
{
  // now we want to check wheather the thing enemy is colliding with is a projectile or not.
  
 Projectile missile = collider.gameObject.GetComponent<Projectile>();
// the collider here is the box collider or the polygon collider that we are colliding to.
// whichever those collider will be are getting back in the OnTriggerEnter2D ().
// that not we want we want to get the gameobject out and to get extract of the gameobject and the other component.
// in this we are grabbing the gameobject of the collider.
// from that gameobject we are grabbing the another  component which is basically the child of the gameobject which is the projectile component.
// and is this missile doesn't exisit it returns no. 
// now we have to check wheather the missile exisit and the collider enemy is colliding with didn't have a projectile component at all.
// so that if we collide with some other component like the player or enemy itself doesn't create any effect at all.
if (missile)
 {
    
   
 }


}

// now we need our laser having collider to hit the enemy and make damage to it.
// we don't need any other collider to make any other effect on our enemies whenever it touches or make contact with them.
create a script (Projectile.cs) in laserprefab
// we don't need anything in this script

public float damage = 100f;

// this is a projectile and anything that has this is a projectile.
// we should trigger the projectile behaviour, whenever we collide with something that is a projectile.
// now we have got OnTriggerEnter2D () to detect our collisions.
// and also we have checked that the enemy is hit by the something which is a projectile component.
// now we are introducing the concept of health that allow us to hit the enemy and make damage to it.
// and to finalize everything we need to call the method Hit ().

public float GetDamage()
{
  return damage;    // this function will deal with the damage we have done.
  
}


public void Hit()
{
  //in this we accept the projectile to destroy the gameObject.
  Destroy (gameObject);

}

// now we have to to deal with the enemy behaviour to handle the damage.(in EnemyBehaviour.cs)
public float health = 150;

void OnTriggerEnter2D (Collider2D collider)
{
  under if condition
  {
    missile.Hit();
    health -= missile.GetDamage();
    if (health <= 0)
    {
      Destroy(gameObject);
    }
  }

}