Using the control settings scripts are pretty simple and strait forward.

## Setting up the buttons.
First thing you want to do is have a scene with buttons (Just regular unity buttons).  
Then take the KeyHandler script (It is found in the KeyButton folder) and put it onto the main camera. [Figure 1]  
Figure 1:  
![Figure 1](https://i.imgur.com/lkyLa4d.png)  
Then you want to go to the button. Add the ButtonScript to the button. You then want to configure it. The name field is what the control key is referenced by. For example if the button is to control what causes the player to move forward a possible name is MoveForward. **Note: Keep track of the name you use as you will need it later.** [Figure 2]  
You then want to define the default key from the list. Just select the default [Figure 2].  
Figure 2:  
![Figure 2](https://i.imgur.com/02PYcrq.png)  
Then you want to make a new On Click () event in the button. The script will be the same script you added to the button. You want to select the Button.onClick method. [Figure 3]  
Figure 3:  
![figure 3](https://i.imgur.com/uNv9g7u.png)  

## Getting the key setting in code.
In order to get the key setting all you want to do is get the KeyHandler script from the main camera and call the method getKey(string name);  
Exmaple:  
```c#
private KeyHandler km;
void Start(){
    km = Camera.main.gameObject.GetComponent<KeyHandler>();
}

void Update(){
    if(Input.GetKeyDown(km.getKey("MoveForward"))){
        Debug.Log("Works!");
    }
}
```
