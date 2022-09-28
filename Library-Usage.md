# Library Usage
Once you have cloned the Java-LDLibraryGL repository, you can import the source code into your IDE workspace. It should then be added as a reference into your game project's classpath. 

The following code demonstrates how to create a derived class of LintfordCore and create a game window using GLFW.

```java
// Import the OpenGL bindings from within the LWJGL framework
import org.lwjgl.opengl.GL11;

// import LDLibrary classes
import net.ld.library.GameInfo;
import net.ld.library.core.LWJGLCore;

/** Create a class which extends LintfordCore. This will be responsible for instantiating and opening an OpenGL window. */
public class GameBase extends LintfordCore {

    public GameBase(GameInfo gameInfo, String[] args) {
        mIsFixedTimeStep = true;

        // use '%appdata%/<gameInfo.applicationName>' (windows) for game storage
        AppStorage.UseLocalDirectory = false;
    }

    // this method allows you to override the default fonts used in various parts of the engine
    @Override
    protected void onInitializeBitmapFontSources(BitmapFontManager pFontManager) {
        super.onInitializeBitmapFontSources(pFontManager);

        ScreenManager.ScreenManagerFonts.AddOrUpdate(ScreenManager.FONT_MENU_TOOLTIP_NAME, "res/fonts/fontKaffeesatz12Bold.json");
        ScreenManager.ScreenManagerFonts.AddOrUpdate(ScreenManager.FONT_MENU_ENTRY_NAME, "res/fonts/fontKaffeesatz14.json");
        ScreenManager.ScreenManagerFonts.AddOrUpdate(ScreenManager.FONT_MENU_BOLD_ENTRY_NAME, "res/fonts/fontKaffeesatz16Bold.json");
        ScreenManager.ScreenManagerFonts.AddOrUpdate(ScreenManager.FONT_MENU_TITLE_NAME, "res/fonts/fontKaffeesatz56.json");

        ScreenManager.ScreenManagerFonts.AddOrUpdate(ToastManager.FONT_TOAST_NAME, "res/fonts/fontKaffeesatz14.json");

        RendererManager.RendererManagerFonts.AddOrUpdate(RendererManager.HUD_FONT_TEXT_BOLD_SMALL_NAME, "res/fonts/fontKaffeesatz12Bold.json");

        RendererManager.RendererManagerFonts.AddOrUpdate(RendererManager.UI_FONT_TEXT_NAME, "res/fonts/fontKaffeesatz14.json");
	RendererManager.RendererManagerFonts.AddOrUpdate(RendererManager.UI_FONT_TEXT_BOLD_NAME, "res/fonts/fontKaffeesatz16Bold.json");
	RendererManager.RendererManagerFonts.AddOrUpdate(RendererManager.UI_FONT_HEADER_NAME, "res/fonts/fontKaffeesatz18Bold.json");
        RendererManager.RendererManagerFonts.AddOrUpdate(RendererManager.UI_FONT_TITLE_NAME, "res/fonts/fontKaffeesatz56.json");
    }

    /** Main entry point for the game. */
    public static void main(String args[]) {
        GameInfo lGameInfo = new GameInfo() { 
            @Override
            public String windowTitle() {
                return "New Game";
            }
        };

        final var lGameBase = new GameBase(lGameInfo);
        lGameBase.createWindow(); 
    }
```

LintfordCore is an abstract class which defines core methods for an OpenGL game. The abstracted methods are called automatically, and sequentially, and comprise the following:

```java
/// This is called once at the start of the application. 
/// From here you can set the initial state for OpenGL.
void onInitialiseGL() {

}

/// This method is also called once, and it provides a convenient
/// place to initialise any other classes for your game.
void onInitialiseApp() {

}


/// This is called once at the beginning of the application 
/// and after onInitialiseGL(). Here you can begin 
/// loading OpenGL resources and using the OpenGL context.
void onLoadContent() {

} 

/// Called once per frame, before onUpdate(), and 
/// is where you can handle input.
boolean onHandleInput() {

}

/// Called once per frame
void onUpdate(GameTime pGameTime) {

} 

/// Called once per frame
void onDraw() {

}
```

## Showing Custom Startup Logo
You can display a static texture during the initial loading of the application by overriding the showStartUpLogo method:

```java
@Override
protected void showStartUpLogo(long pWindowHandle) {
    final var lTexture = mResourceManager.textureManager().loadTexture("LOGO_TEXTURE", "//res//textures//logo.png", LintfordCore.CORE_ENTITY_GROUP_ID);

    // clear the background to a solid color
    glClearColor(0f, 0f, 0f, 1f);
    GL11.glClear(GL11.GL_COLOR_BUFFER_BIT | GL11.GL_DEPTH_BUFFER_BIT);

    // we need a texture batch to display the texture (it can be immediately released)
    final var lTextureBatch = new TextureBatchPCT();
    lTextureBatch.loadGLContent(mResourceManager);
    lTextureBatch.begin(mHUD);
    lTextureBatch.draw(lTexture, 0, 0, 256, 256, -128, -128, 256, 256, -0.1f, ColorConstants.WHITE);
    lTextureBatch.end();
    lTextureBatch.unloadGLContent();

    glfwSwapBuffers(pWindowHandle);

}
```
# Input

## Custom key Binds

You can also define custom key binds and attach them to pre-defined actions. You can then directly poll these custom actions to see if the user-bound key has been pressed.
The following code demonstrates this:

```java
public class BaseGame extends LintfordCore {

	// members variables and constructor omitted //

	@Override
	protected void onInitializeInputActions(EventActionManager pEventActionManager) {
 	   pEventActionManager.registerNewEventAction(InputEventActions.INPUT_ACTION_EVENT_FIRE_PRIMARY, GLFW.GLFW_KEY_X);
 	   pEventActionManager.registerNewEventAction(InputEventActions.INPUT_ACTION_EVENT_JUMP, GLFW.GLFW_KEY_SPACE);
  	   pEventActionManager.registerNewEventAction(InputEventActions.INPUT_ACTION_EVENT_MOVE_LEFT, GLFW.GLFW_KEY_A);
 	   pEventActionManager.registerNewEventAction(InputEventActions.INPUT_ACTION_EVENT_MOVE_RIGHT, GLFW.GLFW_KEY_D);
  	   pEventActionManager.registerNewEventAction(InputEventActions.INPUT_ACTION_EVENT_MOVE_UP, GLFW.GLFW_KEY_W);
 	   pEventActionManager.registerNewEventAction(InputEventActions.INPUT_ACTION_EVENT_MOVE_DOWN, GLFW.GLFW_KEY_S);

 	   super.onInitializeInputActions(pEventActionManager);

	}

	@Override
	public boolean handleInput(LintfordCore pCore) {
		final var lEventActionManager = pCore.input().eventActionManager();

		if (lEventActionManager.getCurrentControlActionState(InputEventActions.INPUT_ACTION_EVENT_FIRE_PRIMARY)) {
			// fire the primary weapon
		}
	}
}
```

You can change the key binding later by changing the 'boundKeyCode' variable within the EventAction instance (for example, from the GLFWKeyCallback method):

```java
@Override // GLFWKeyCallback
public void invoke(long pWindow(int pKey, int pScanCode, int pAction, int pMods) {
	mSelectedEventAction.boundKeyCode = pKey;
}
```

