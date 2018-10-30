
// in this we are going to add some partical system in our hierarchy.
// in a partical system we have one emitter which emits whole bunch of particals and also have ful control over the partical.
// a partical system is a component that we add to a game object.
// then we use modules to control the behaviour of our partical system.
Explosion partical effect
// in this we are exploding our enemies creating a particle effect using a full sprite sheet animation.
// then we will hook it up in our code so that we can trigger it when enemy dies.
// we can't just directly apply aur image to partical system we need to create a material and then assign the image to material and then assign the material to the partical system.
// so we have done changes in our partical system regarding our sxplosion textures
// renderer -> material (added our explosion material), texture sheet animation -> added tiles, start frame and cycles.
// explosion -> duration, start lifetime, start speed, start size, start color (to gradient).
// emission -> rate over time, shape -> sphere, roataion over lifetime -> angular velocity.
// now we need to explode our enemies and trigger our partical system.

in (EnemyBehaviour.cs)
// in this script we need to trigger our explosion effect when the enemy dies.
// the code where we have created our destroy enemy we need to create new method Die ()
// within our method we are destroying our game object and because we are destroying our gameobject 
// if we instantiate a particle effect that belongs to this game object that partical will destroy as well.
// so we need to create it as a gameobject which can live for a movement and then destroyed when it is rared to destroy.

[SerializeField] GameObject deathVFX ;
[SerializeField] float durationForExplosion = 1f ; 

private void OnTriggerEnter2D ()
{
  under if ()
  {
    then also under if ()
    {
      Die ();
    }
  }
 
}


private void Die ()
{
  Destroy(gameObject);
  GameObject explosion = Instantiate (deathVFX, transform.position, transform.rotation);          // transform.positon of enemy itself itself
  Destroy (explosion, durationForExplosion);
  
}