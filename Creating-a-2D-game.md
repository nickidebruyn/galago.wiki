# How to setup my code so that I can make a 2D game?
Well this is very simple and easy to do. First you need to follow the instruction in [Where to start?](https://github.com/nickidebruyn/galago/wiki/Where-to-start%3F)

* When you have completed that you may open the Main java class for this project.
* After opening the class you have to make sure to extends the class Base2DApplication.
* Implement all abstract methods.
* Add a default constructor which will call the super class's constructor and give the values required.
* Make sure the main() method calls the default constructor.

Here is some sample code:


***
`     package mygame;

import com.bruynhuis.galago.app.Base2DApplication;
import com.bruynhuis.galago.resource.EffectManager;
import com.bruynhuis.galago.resource.ModelManager;
import com.bruynhuis.galago.resource.ScreenManager;
import com.bruynhuis.galago.resource.SoundManager;
import com.bruynhuis.galago.resource.TextureManager;

/**
 * This is an example of a 2D game
 * 
 * @author nicki de bruyn
 */
public class Main extends Base2DApplication {

    /**
     * Here we have the default constructor calling the constructor in the super class Base2DApplication
     * The values we pass in will be:
     *  - Title for the game
     *  - Native width
     *  - Native height
     *  - Default player save file name
     *  - Font: null if you wish to use the default font
     *  - Splash image path: path to the splash image null for none
     *  - resizable boolean: if the player can choose his window size
     */
    public Main() {
        super("My Game Title", 1280, 720, "playersavefile.save", null, null, false);
    }   

    public static void main(String[] args) {
        new Main();
    }

    @Override
    protected void preInitApp() {
        //The preInitApp() method will be called before any of the screens are initialized
        
    }

    @Override
    protected void postInitApp() {
        //The postInitApp() method will be called before any of the screens are initialized
        
    }

    @Override
    protected boolean isPhysicsEnabled() {
        //return true if you are going to use 2D physics
        return true;
    }

    @Override
    protected void initScreens(ScreenManager sm) {
        //Here we need to initialize the different screen in you game
        //example
        sm.loadScreen("menu", new MenuScreen());
        
    }

    @Override
    public void initModelManager(ModelManager mm) {
        //here we pre load models or materials you might use in the game.
        
    }

    @Override
    protected void initSound(SoundManager sm) {
        //in this method we preload the sounds and music for the game
        
    }

    @Override
    protected void initEffect(EffectManager em) {
        //In the effect manager we can pre load particle emitters.
        //this will normally link to a jME scene file (.j3o) which contains a particle emitter.
        
    }

    @Override
    protected void initTextures(TextureManager tm) {
        //preload any textures if needed.
        
    }

}
`