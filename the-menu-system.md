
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
