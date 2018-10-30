 
// we want to trigger the sound effect for that we need to trigger some of our field.
 --- enemy kill
 --- enemy shooting
 --- player killed
 --- player shooting

// we also need to consider somethings that need for our sound to make effect on.
 --- where to play the sound effect
 --- is your sound effect too loud or soft
 --- how can you easily control your sound effect 

in EnemyBehaviour.cs

public AudioClip deathVFX;
public [Range(0,1)] flaot deathSoundVolume = 0.7f;
[SerializeField] AudioClip shootSound;
[SerializeField] float shootSoundVolume;

private void Die ()
{
 AudioSource.PlayClipAtPoint (deathVFX, Camera.main.transform.position, deathSoundVolume);
}
// we need to play our audio clip firesound
// now we find some problem using the transform.position as it produces the sound where our camera is.
// but this makes a little problem as it gives a disturbance when the sound is being played.
// so we use camera.main so that the effect of camear could not just disturb the loacation of oir sound effect.
// at my current location which is the represernted by the current loacation of transform. 
// as we don't want to play our audio at full sound so we want to play our audio so we can alter that in inspector.
private void Fire()
{
  below laser.getcomponemt
  AudioSource.PlayClipAtPoint (shootSound, camera.main.transform.position, shootSoundVolume);
}


in playermovement.cs

public AudioClip deathVFX;
public [Range(0,1)] flaot deathSoundVolume;
[SerializeField] AudioClip shootSound;
[SerializeField] float shootSoundVolume;

private void Die()
{
  Destroy(gameObject);
  AudioSource.PlayClipAtPoint (deathVFX, Camera.main.transform.position, deathSoundVolume);
  
}


IEnumerator FireContinuously ()
{
  below laser.getcomponent
  AudioSource.PlayClipAtPoint (shootSound, camera.main.transform.position, shootSoundVolume);

}
