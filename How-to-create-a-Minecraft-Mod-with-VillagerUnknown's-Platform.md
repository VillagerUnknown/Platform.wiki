_This page is a work in progress_

The process to create a Mod with Platform is very simple. It's a typical fabric mod with cloth config and mod menu. The key difference is how we use Platform to register the config and build the PlatformMod object.

Creating a Mod with Platform depends on 4 things:
1. Entrypoint - We'll register the Mod with Platform at the Entrypoint.
2. Config - Platform uses Cloth Config.
3. Mod Menu Client Integration.
4. Features - The features that make up the mod.

For this tutorial we'll imagine that we're making the "AuthorName's Unique Mod Name" mod. When setting up our mod we'll want to ensure that we have a `main/resources/assets/uniquemodname` directory for our `lang` directory and icon. Some files, such as blockstates, models, worldgen, etc. will have to be placed in a `main/resources/assets/authorname-uniquemodname` directory.

# 1. Entrypoint

In the mod's entrypoint we'll define the platform name, register the mod with Platform, and then assign the returned values from the registration to properties within the mod.

After we've registered the mod and assigned the properties we can initialize the mod.

Platform includes a Feature Manager. We specify the initialization method when we add the feature. We can add as many features as we want to help keep the mod organized.

`

	public class Uniquemodname implements ModInitializer {
		
		public static PlatformMod<UniquemodnameConfigData> MOD = null;
		public static String MOD_ID = null;
		public static Logger LOGGER = null;
		public static UniquemodnameConfigData CONFIG = null;
		
		@Override
		public void onInitialize() {
			// # Define the platform name (this replaces "villagerunknown")
			Platform.define( "authorname" );

			// # Register Mod w/ Platform
			MOD = Platform.register( "uniquemodname", Uniquemodname.class, UniquemodnameConfigData.class );
			
			// # Set the Mod's properties from the PlatformMod object.
			MOD_ID = MOD.getModId();
			LOGGER = MOD.getLogger();
			CONFIG = MOD.getConfig();
			
			// # Initialize Mod
			init();
		}
		
		private static void init() {
			Platform.init_mod( MOD );
			
			// # Activate Features
			featureManager.addFeature( "uniqueIdea", uniqueIdeaFeature::execute );
		}
	}

`

# 2. Config

Setup your Config as you normally would. The name will require the platform prefix.

`

	@Config(name = "authorname-uniquemodname")
	public class UniquemodnameConfigData implements me.shedaniel.autoconfig.ConfigData {
		
		/**
		 * General
		 */
		
		@ConfigEntry.Category("General")
		public int uniqueConfigItem = 0;
		
	}

`

# 3. Mod Menu Client Integration

Setup your Mod Menu Client Integration as you normally would.

`

	public class ModMenuIntegration implements ModMenuApi {
		
		@Override
		public ConfigScreenFactory<?> getModConfigScreenFactory() {
			return parent -> AutoConfig.getConfigScreen(UniquemodnameConfigData.class, parent).get();
		}
		
	}

`

# 4. Feature

Now you're ready to add features. Every feature starts like this:

`

	public class uniqueIdeaFeature {
		
		public static void execute() {
			// # Your feature initializes here.
		}

	}

`