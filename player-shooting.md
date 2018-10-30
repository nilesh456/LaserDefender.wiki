
to make a player shoot we have to build a projectile to make them shoot.
now after that - 
[SerializeField] Gameobject laserPrefab;
[SerializeField] float projectileSpeed = 10f;

// now we have to make a spawn of our laser to be shoot. for that we need to create a method in update, Fire();
how to fire - is like the input for the player to fire something.

private void Fire () 
{
 if (Input.GetKeyDown("left ctrl"))  (fire1 is the input axis to fire from a player.)
 {
   // now we want create/instanciate something.

  GameObject laser= instantiate (laserPrefab, transform.position, Quaternion.identity) as GameObject;

   // thing we are insatntiating is the laser prefab.
   // where do we want to place the laser in the screen.
   // here we have to set the roataion for the laser to be shooted (Quaternion.identity "says just use the rotation without mentioning it.")
   // after that we ahve to set the rigidbody2D to the laser to shoot it upward.
   // we have to the handle the instantiated object as a gameobject.
   // we have to move the gameobject so

  laser.GetComponent<Rigidbody2D>().velocity = new Vector2(0, projectileSpeed);
 }
}


//coroutine - wait untill something gonna be happen.
 -it a method which is used to suspend anything (also known as yield.)
 - statement 
	StartCoroutine (coroutine name());  // call it from the start method
 	IEnumerator coroutine name ()
 	{
          // things to do.
 	  yield return new waitforsecond();
 	  // things to do
	}
 -it is basically used to return something at some particular time instances.
 -or we can say that it gave the same value after the given time period.

[SerializeField] float projectileFiringPeriod = 0.1f;
coroutine firingCoroutine ;  // to hold the value of corouting running in this specific var.

now to fire continuously by using coroutine 
in fire method ()
{
 under if condition ()
   {
     // calling the coroutine after it is being created. 
        firingCoroutine = StartCoroutine (FireContinuously());
   }
     // now the coroutine is started now we have to stop the coroutine as we press the button again.
  if(Input.GetKeyUp("space"))
    {
      StopCoroutine(firingCoroutine);    
    }
}

// to repeatedly fire the laser 
IEnumerator FireContinuously ()
{
 while (true)  //it  is used as when the FireContinuously is being called it will remain throughout the session.
  {
   GameObject laser = instantiate (laserPrefab, transform.position, Quaternion.identity) as GameObject;
   laser.GetComponent<Rigidbody2D>().velocity = new Vector2(0, projectileSpeed);
   yield return new WaitForSeconds(projectileFiringPeriod);
  }
}


if we can see in our area that the laser is bouncing of the area. 
So we need to destroy the laser as soon as it passes through the game area.
for that we need a triggering object (which can use to destroy object as soon as object collides with it.)

private void OnTriggerEnter2D(Collider2D collision)
{
  Destroy(collision.gameObject); //destroy the instance of game object.
}
// by adding collider to our laser we can destroy the instances of laser when it collides with the shredder.
