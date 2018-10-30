
// in this we are going to make our enemy to shoot back at the player.
in (EnemyBehaviour.cs)

public GameObject projectile;
public float projectileSpeed = 10f;

// next we want to spawn the laser on every update on our player.

void Update ()
{
  // we are going to give some little offset to our enemylaser so that they just apper slightly beloe the enemy.
 
 vector3 startPosition = transform.position + new vector3 (0,-1, 0);              // we want our enemylaser just below the enemy.
 
  // after that we can see that they are just spawning at middle of the gamescreen.
  // its because we are not adding any velocity to our projectile.
  // and for adding velocity we get hold of our projectile itself and we do that by grabbing what is returned from instantiate.
  



  GameObject missile = Instantiate(projectile, startPosition, Quaternion.identity) as GameObject;
  missile.rigidbody2D.velocity = new vector2(0, -projectileSpeed);        // because the missile is currently pointing upwards so we need our enemylaser to go downward.
  missile.GetComponent<Rigidbody2D>().Velocity = new vector2(0, -projctileSpeed);

  // to spawn the enemylaser at every position of enemy.
  // we dont want any rotation.
  // after instantiate we see that the enemy laser is spawning under the enemy and make them destroy at instant.
  // instantiate returns a object not a gameobject so we have to tell him that we want a gameobject in return.
}

// now we have our collider on our player now we need to do something when it get hit by enemylaser.
// in our (playermovement.cs)

public float health = 1000f;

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

}    // now the enemy can also kill us in some hits 

// now we have to tune the frequency of our enemy to shoot the minimum no. of enemylaser.
// firing propability depends on two things 
   - the time elapsed
   - the intended frequency
// and they relate to each other because (probability of fire = time elpsed * intended frequency)
// and we use Random.value() to fire given a probability.
in (EnemyBehaviour.cs)

public float shotsPerSeconds = 0.5f;       // which is the frequency at which enemy will be firing.

void Update 
{
  float probability =  Time.deltaTime * shotsPerSeconds;
  // how to get from our probability to actually making a fire.
  if (Random.value < probability)            // random.value is b/w 0 and 1 because its homogeneous and it can get the value of 0.1 and so on.
  {
    Fire();
    
  }
}


void Fire ()
{
  vector3 startPosition = transform.position + new vector3 (0,-1, 0);
  GameObject missile = Instantiate(projectile, startPosition, Quaternion.identity) as GameObject;
  missile.rigidbody2D.velocity = new vector2(0, -projectileSpeed);
}

// after all that we have to shift the position of the player laser slightly above the player ship
// so that it will not get destroyed by its own laser.
in (Playermovement.cs)

under while condition 
{
  vector3 offset = new vector3 (0, 1, 0);
  GameObject laser = Instantiate(laserPrefab, transform.position + offset, Quaternion.identity);
}