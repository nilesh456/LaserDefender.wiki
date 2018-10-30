
// in this we are move the background upside down so that the game are woould be more realistic.
// it is donw with the help of the gameobject called quad.
// this is a gameobject which connects the axis both (+ve and -ve) so that they work as a for loop and can move along the side.
// for this we need to make our background to work as a texture.

in (BackgroundScrolling.cs)
[SerializeField] float backgroundScrollingSpeed = 0.2f;
vector2 offSet;                       // we need to have a speed that we want to apply on our background.
Material myMaterial;                  //to connect our code with the meshrenderer material.

in void start method
{
  myMaterial = GetComponent<Renderer>().material;             // we need to get the component that is in the material which is our background.
  offSet = new Vector2(0, backgroundScrollingSpeed);          // we need to give our offSet some sort of value when we start our script.

}

and then finally within our update method 
{
   myMaterial.mainTextureOffset += offSet * Time.deltaTime;          // mainTextureOffset to get the access of our main texture offset in the inspector panel of quad.
                                                                    
}

                                                           introducing the partical system
// in this we are going to add some partical system in our hierarchy.
// in a partical system we have one emitter which emits whole bunch of particals and also have ful control over the partical.
// a partical system is a component that we add to a game object.
// then we use modules to control the behaviour of our partical system.
