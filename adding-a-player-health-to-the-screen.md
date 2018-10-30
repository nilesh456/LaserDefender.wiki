
// in this we are going to display the health of our player.
// so that we can be more familir with the health of the player also.
// we also don,t want to display in the end screen of the game.
// so if we get hit from the enemy laser player health decreases side ways.
// and then we start the game over then we can be able the feath the health of the player as max.
 --- add a text field in the game screen and in that add a script (HealthDisplay.cs)

in PlayerMovement.cs 
below private void Die ()
{
}

public int GetHealth ()
{
  return health;
{

in HealthDisplay.cs
using UnityEngine.UI;

Text healthText;
Player player;

void Start ()
{
  healthText = GetComponent<Text>();
  player = FindObjectOfType<Player>();
}

void Update ()
{
  healthText.text = player.GetHealth().ToString();

}