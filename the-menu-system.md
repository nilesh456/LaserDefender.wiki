
// in this we have to go around our menu system and enhance it better.
// for that we need to scenes to play around.
// our start screen and end screen which will help us to communicate b/w the scenes we have created.
// in this we have some buttons which e=will tell us what we can do with particular button to navigate b/w the scenes.
// after that we need to manage the levels which means we have to see that if we click on any button what is the main function of that button.
// and also it will tell us in which seen we are being directed.

for that we need to manage the levels in (levelmanager.cs)
public void LoadLevel(string name)             // creating a class which we can use in our inspector panel to call the levels by the name of the scenes.
{
		
  Debug.Log ("New Level load: " + name);
		
  Application.LoadLevel (name);
	      // here we are just creating the levels that can be called if we only write their name on the inspector panel.
                                      // which also means that we are calling the levels by its name instead of telling always the code to load the levels for us.
}

	

public void QuitRequest()
{
		
  Debug.Log ("Quit requested");
		
  Application.Quit ();
	
}
// we have add the prefab on the button script which is add to inspector panel of any button we have added in our game scenes.
// then we have to select editor and runtime.
// then add the prefab of the levelmanager.
// select the class which is suitable for the particular button.
// then the button will behave as designed in the level manager.

//now we have to pass the score the to the end screen so that if we get crashed in our game then we can just pass the score to the final screen to be updated.
// and for that we have scorekeeper.Reset () method in our script that keeps track of the score which we want to show in the final screen.
//  for that we are going to grap the score so that score is kept in the static variable.
// static variable means that is kept in the class or the object.
// so we are not going to keep the scorekeeper we create but we are going to keep it in the template for score keeper objects.
// and we are going to use that score to display in the final scene. 
// then we are going to reset it to zero.
in PlayerMovement.cs
private void Die ()
{
  LevelManger man =  GameObject.Find("LevelManager").GetComponent<LevelManager>();               // find the level manager object
                                                                                                 // we need to get component inside the level manger object which is level manager component.
                                                                                                
  man.LoadLevel("End Screen");

}

in ScoreKeeper.cs 
// we have to just make the things to be static so that we can pass them from one scenes to another.
// it does two things 
 --- keeps the score in the scorekeeper even when there is no scorekeeper object instead of saving the score value against an instance of something 
 --- we store it against the templates so the template itself keeps the track of the value as the class keeps track of the score.
in ScoreDisplay.cs

using UnityEngine.UI;

void Start ()
{
  Text myText = GetComponent<Text>();
  myText.text = ScoreKeeper.score.ToString ();
  ScoreKeeper.Reset ();
}