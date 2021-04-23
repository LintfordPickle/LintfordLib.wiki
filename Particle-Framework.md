The particle system in LintfordCore comprises of emitters and systems. The particle systems are where the actual particles are rendered, and they can contain any number of initializers (affecting the initial state of a particle) and modifiers (run once per particle in the update loop).
The particle emitters are a collection of nested particle systems which also controls the spawning of the particles.

Here is an example of a particle system data file:

```json
{
	"name":"PARTICLESYSTEM_FIRE",
	"maxParticleCount":128,
	"textureName":"ParticleTexture",
	"textureFilename":"res//textures//textureParticles.png",
	"textureFilterMode":"0",
	"particleLife":"250",
	
	"initializers" : [ 
	
		{ 
			"className":"ParticleSourceRegionInitializer",
			"srcX":0,
			"srcY":0,
			"srcW":16,
			"srcH":16
		}, 
		
		{ 
			"className":"ParticleDestinationRegionInitializer",
			"width":8,
			"height":8
		}, 
		
		{
			"className":"ParticleRandomSizeInitializer",
			"minValue":0.5,
			"maxValue":1.0
		},
		
		{
			"className":"ParticleFireColorInitializer",
			"redMin":"255",
			"redMax":"255",
			"greenMin":"128",
			"greenMax":"255",
			"blueMin":"0",
			"blueMax":"30"
		},
		{
			"className":"ParticleRandomOffsetInitializer",
			"minValue0":-3,
			"maxValue0":3,
			"minValue1":-2,
			"maxValue1":2
		}
	
	],
	
	"modifiers" : [
	
		{
			"className":"ParticleLifetimeAlphaFadeOutModifier"
		}, 
		{
			"className":"ParticleGravityModifier",
			"gravity": -0.98
		}, 
		{
			"className":"ParticlePhysicsModifier"
		}
	
	]
	
}
```

note: the texture will be automatically loaded if the texture manager cannot find it in the resource manager.

The following is an example of a particle emitter which uses the particlesystem_fire above as well as a particlesystem_smoke:

```json
{
	"name":"EMITTER_FIRE",
	"displayName":"EMITTER_FIRE", 
	
	"childEmitters" :
	[
	    {
	  		"name":"EMITTER_FIRE_CHILD_SMOKE",
	  		"displayName":"CHILD_FIRE_EMITTER_SMOKE",
			"particleSystemName":"PARTICLESYSTEM_SMOKE",
			"emitTimeMin":40,
			"emitTimeMax":80,
			"emitAmountMin":1,
			"emitAmountMax":3,
			"PositionRelOffsetX":0,
			"PositionRelOffsetY":-10
	  	},
		{
			"name":"EMITTER_FIRE_CHILD_FIRE",
			"displayName":"CHILD_FIRE_EMITTER_FIRE",
			"particleSystemName":"PARTICLESYSTEM_FIRE",
			"emitTimeMin":10,
			"emitTimeMax":20,
			"emitAmountMin":1,
			"emitAmountMax":2,
			"PositionRelOffsetX":0,
			"PositionRelOffsetY":0
	  	}
	  	
	]
	
}
```


The following class will demonstrate how to load bring it all together and get a fire rendered from particles.

```java
public class BaseGame extends LintfordCore {

	// ---------------------------------------------
	// Variables
	// ---------------------------------------------

	private ParticleFrameworkData mParticleFrameworkData;

	private ParticleFrameworkController mParticleFrameworkController;

	private ParticleFrameworkRenderer mParticleFrameworkRenderer;

	// ---------------------------------------------
	// Core-Methods
	// ---------------------------------------------

	@Override
	protected void onInitializeApp() {
		super.onInitializeApp();

		mParticleFrameworkData = new ParticleFrameworkData();
		mParticleFrameworkData.initialize(this);

		mParticleFrameworkController = new ParticleFrameworkController(mControllerManager, mParticleFrameworkData, LintfordCore.CORE_ENTITY_GROUP_ID);

		mGameCamera = setNewGameCamera(null);

		// We need to create a new instance of the emitter (which will automatically instantiate the needed particle systems) 
mParticleFrameworkController.particleFrameworkData().emitterManager().getNewParticleEmitterInstanceByDefName("EMITTER_FIRE");

	}

	@Override
	protected void onLoadGLContent() {
		super.onLoadGLContent();

		final var lRendererManager = new RendererManager(this, "Main Screen", LintfordCore.CORE_ENTITY_GROUP_ID);
		mParticleFrameworkRenderer = new ParticleFrameworkRenderer(lRendererManager, LintfordCore.CORE_ENTITY_GROUP_ID);
		mParticleFrameworkRenderer.initialize(this);

		mParticleFrameworkRenderer.loadGLContent(mResourceManager);

	}

	@Override
	protected void onUpdate() {
		super.onUpdate();

		mParticleFrameworkRenderer.update(this);

	}

	@Override
	protected void onDraw() {
		super.onDraw();

		mParticleFrameworkRenderer.draw(this);

	}

}
```