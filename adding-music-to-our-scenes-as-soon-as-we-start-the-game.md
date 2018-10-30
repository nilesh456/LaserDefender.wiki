
in MusicPlayer.cs

public AudioClip startClip;
public AudioClip gameClip;
public AudioClip endClip;

// these three audio file is going to play depending on our level.
// way to play any audio clip is to attach the audio source.
 
private AudioSource music; 
in void start ()
{
  // we need to define what these music is 
  in else 
  {
    music = GetComponent<AudioSource>(); 
    music.clip = startClip;
    music.loop = true; 
    music.Play ();               
  }

}

void OnLevelWasLoaded (Int Level)    // it will take the integer value to know which level is being loaded.
{
  Debug.log(" MusicPlayer: Loaded level "+level);
  // whenever we load the new level first thing we need to do is to stop the music which is going on.
 
   music.Stop ();
 
   // then we are going to change the audio clip everytime we load the new level.
  
  if (Level == 0)
  {
    music.clip = startClip ;
  }
  if (Level == 1)
  {
    music.clip = gameClip ;
  }
  if (Level == 2)
  {
    music.clip = endClip ;
  }
  music.loop = true;
  music.Play();
 
}

