
// in thiss we will keep the track of the score and update the ui system.
// attach the score to the text ui element.
// in  rthis we can use the gameobject.find() function to get the score game object .
// the getcomponent() method to get the scoorekeeper from enemy controller.
// in (scorekeeper.cs)

using UnityEngine.UI;

public int score = 0;
private Text myText;

// we have to update the text so we will be able to get the component of textin the start funtion of score keeper then update that whenever we change the score. 

void Start ()
{
  myText = GetComponent<Text>();
  Reset ();
}

public void Score (int points)
{
  score += points;         // to add the ponts on the score text.
  myText.text = score.ToString();
}

public void Reset ()
{
  score = 0;                        // to reset the score to zero.
  myText.text = Score.ToString(); 
}

// now we need to keep the score from enemy in enemybehaviour.
// whenever we craete a enemy we gonna hold the score keeper object.
// then call it whenever we dies to update the score.
in (EnemyBehaviour.cs)
// first thing the enemy need in the script is the value for the score.
// how much is enemy worth of the player.

public int scoreValue = 150 ;                  // per enemy hit.
private ScoreKeeper scoreKeeper;

void Start ()
{
  scoreKeeper = GameObject.Find ("Score").GetComponent<ScoreKeeper>();
// another way of geeting hold of something dynamically.
// because we are creating them at the run time we don't really have the way to passing the scorekeeper in the inspector so we have to find it dynamically whenever we get.
// we create our enemy and getcomonent is to make sure that we are talking to the score keeper directly.
// as we don't need to talk to the transform or something else but instead i want to talk to the score keeper that will return a object of type score keeper from (ScoreKeeper.cs)
}

void OnTriggerEnter2D ()
{
  if ()
  {
   if ()
   {
     scoreKeeper.Score(scoreValue);
   }
  }

}