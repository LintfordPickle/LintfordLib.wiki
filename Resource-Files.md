The LDLibrary can automatically manage certain resource file types to make accessing them within the game simpler. Assets which can be loaded using the ResouceManager are:

+ Textures (.png)
+ Fonts (.tff)
+ SpriteSheets (.json)
+ SpriteGraphs (.json)
+ Audio (*.wav)
+ Music (*.ogg)

Resource files can be loaded both from files (using a relative path such as "res/textures/textureWorldMap.png") and from resources (using a relative path to an embedded resource such as "/res/fonts/fontSystem.ttf").

Here are some examples of loading resources in your game:

```java
public class ResourcesDemo {
        // Variables
        private SpriteSheetDefinition mCharacterSpriteSheet;
        private SpriteInstance mCharacterSprite;

        private SpriteBatch mSpriteBatch;

	// Constructor
	public ResourcesDemo() {
                mSpriteBatch = new SpriteBatch();
	}

	void onLoadGlContent(LintfordCore pCore) {
		mCharacterSpriteSheet = mResourceManager.spriteSheetManager().loadSpriteSheet("res//spritesheets//spritesheetCharacter.json", LintfordCore.CORE_ENTITY_GROUP_ID);
		// Load a sprite instance as defined within the spritesheet
		mCharacterSprite = mCharacterSpriteSheet.getSpriteInstance("idle");

		// Load a texture from a resource stream
		final var lCustomTexture = TextureManager.textureManager().loadTexture("TEXTURE_WORLD", "/res/textures/textureWorld.png");

		// Load a new font resource
		final var lFontUnit = mResourceManager.fontManager().loadNewFont("FONT_INGAME_16", "res/fonts/arial.ttf", 16);

                mSpriteBatch.loadGlContent(pCore);
	}

        void onUnloadGLContent() {
                mSpriteBatch.unloadGlContent();
        }

        void onUpdate(LintfordCore pCore) {
		mCharacterSprite.update(pCore);
        }

        void onDraw(LintfordCore pCore) {
		GL11.glClear(GL11.GL_COLOR_BUFFER_BIT | GL11.GL_DEPTH_BUFFER_BIT);

		mSpriteBatch.begin(mHUD);
		mSpriteBatch.draw(mCharacterSpriteSheet, mCharacterSprite, -.01f, ColorConstants.WHITE);
		mSpriteBatch.end();
        }
}
```

Some resources, such as textures, can be hot swapped while the application is running. To activate this, you can specify the ResourceManager in LintfordCore should watch a texture directory for changes. Any changes to file within the directory wil cause all files to be reloaded. To do this, for example, use:

```
mResourceManager.watchTextureDirectory("res/textures");
```