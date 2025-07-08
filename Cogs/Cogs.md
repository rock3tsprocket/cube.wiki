# How to install a cog
> [!NOTE]
> Cogs from the official Goober might use some stuff in the global variables module.
> Cube does not use modules from Goober. To fix this, define whatever needs defining
> in the cog itself with the variables from the official Goober's globalvars module 
>  and remove the `import modules.globalvars` or if something is is already defines
> in the .env, replace that line with `from dotenv import load_dotenv` and add 
> `[VARIABLE] = os.getenv("[VARIABLE]")` for every variable necessary.

1. Add the cog to the cogs directory