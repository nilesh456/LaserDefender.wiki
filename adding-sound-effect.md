 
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