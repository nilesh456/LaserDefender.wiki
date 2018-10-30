
// if we have less no. of waves to play with then we can easily redo it by looping the waves.
// so that the waves can be looped over and over many times.
in (EnemySpawner.cs)

[SerializeField] bool looping = false;

within our start method
// we are going to change the start method so if some call the start method its going to return some value in it.
IEnumerator Start ()
{
  do
  {
    yield return StartCoroutine(SpawnAllWaves());
  }
  while(looping);

}
