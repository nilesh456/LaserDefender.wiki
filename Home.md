movement and time.deltatime (concept) for player movement
player movement happen to be in update function as it requires the most of the movement inn single frame.
for that we need to create a method called Move(); (not created yet so need to create a method called move ())
[SerializeField] float moveSpeed = 10f;


private void Move ()
{
var newXPos = tansform.position.x + deltaX;
var deltaX = Input.GetAxis("Horizontal") * Time.deltaTime *moveSpeed; (horizontal is used to for refering the axis named in the input panel.)
var newYPos = tansform.position.y + deltay;
var deltaY = Input.GetAxis("Vertical") * Time.deltaTime *moveSpeed;
tranform.position = new Vector2(newXPos, newYPos);
// time.deltatime is used to make the frame rate independent of computer.using this unity can tell us how long doos the last frame work.
// using time.deltatime the speed will go same for all the computer. and for giving the speed to the object to need to create a 
}


restricting the movement of player for the camera view purpose in this we use the ViewPortToWorldPoint().
for this we need to clamp the position of the player.
in start method we need to set the boundry for movement by crreating a method called SetUpMoveBoundries ();

[SerializeField] float padding = 1f; (it is used to restrict the position of the playe upper an bottom boundries.)

float xMin;
flaot xMax;
float yMin;
flaot yMax;

private void SetUpMoveBoundries ()
{
 // we need to know about which camera we are talking about for that 
 Camera gameCamera = Camera.main;
 // now we need to set the min and max position where the player can move
 xMin = gameCamera.ViewPortToWorldPoint(new Vector3(0,0,0)).x + padding; (.x indiactes that the total space our player can move in main camera.)
 xMax = gameCamera.ViewPortToWorldPoint(new Vector3(1,0,0)).x - padding;
 // next thing to do is to clamp our movement.
 yMin = gameCamera.ViewPortToWorldPoint(new Vector3(0,0,0)).y + padding;
 yMax = gameCamera.ViewPortToWorldPoint(new Vector3(0,1,0)).y - padding;
} 

// for that we need to use mathf.clamp ()
that changes will be done in 
private void Move ()
{
 var newXPos = Mathf.Clamp(transform.position.x + deltaX, xMin, xMax);
 var newXPos = Mathf.Clamp(transform.position.y + deltay, yMin, yMax);
}

// after that it is obsious that our player pivot point is in center so we need to do some padding in it
