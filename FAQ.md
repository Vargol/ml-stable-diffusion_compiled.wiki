Welcome to the ml-stable-diffusion_compiled wiki!

F.A.Q

# It still took a while, two minutes, to load the compiled model, why ?
The 'first' time a compiled model is loaded the ANECompiler does an optimisation pass and this is actually the slow part of compilation.
So the next time you run is should be much faster and take a few seconds to load.

Other things that seem to trigger a optimisation pass are...
* Changing the compute units used to run image creation
* Moving the model files.

# How do I convert a Stable Diffusion pytorch model ?
Use the torch2coreml model, you can run this as a script script too.
You will need a Hugging Face (HF) account to download the orignal model.
Note there are ready converted models on HF but it seems to be random as too whether they work or not. 

`python -m python_coreml_stable_diffusion.torch2coreml --convert-unet --convert-text-encoder --convert-vae-decoder --convert-safety-checker --model-version stabilityai/stable-diffusion-2-1-base -o ../cormel_models`

Note the model version is the HF name, it will download the pytorch model from HF and convert it. Models can be multiple GB is size
so be prepared to download that much. 
If you've used HF models before they may be in a cache directory HF uses, the script will pick it up from there instead.
The script does not over write existing models 

# How to I compile a model ?

Use the save_compile.sh script

``./save_compile.sh /path/to/model.mlpackage  compute_unit``

e.g.

`./save_compile.txt /Users/xxx/apple_sd/Stable_Diffusion_version_stabilityai_stable-diffusion-2-1-base_text_encoder.mlpackage ALL`

This will save the models compiled model in the same directory as the mlpackage, where is where the pipeline script expects to find it. Repeat this for the vae, unit and safety checker models.  

# How do I run the pre-compiled model ?
Same command as before see the README for more details

`python python_coreml_stable_diffusion/pipeline.py  --model-version stabilityai/stable-diffusion-2-1-base  -i ../test --prompt "a painting of wynona ryder in a futuristic setting done in the pointillism style"  -o ../output  --compute-unit ALL  --seed 2789`

If there's pre-compiled model with the same name in the same directory as the mlpackage model it will use that in preference.


# The save_compile.sh script fell over with a huge error message, why ?
It doesn't work with models on external drives, or soft linked directories to external drives.
There's something strange about the Apple API to overwrite files from a program or script that breaks with external drives
as it uses URL's it seems to see that a cross domain acion and forbids it like many web servers prevent you from loading 
web site scripts form multiple servers
There's probably a better way to do it,


# How do I generate sizes other than 512x512 ?
Im theory you have to convert the model using the --latent-w --latent-h setting for you width and height.
I've not tried it yet though.

# How do I train a model ?
This repoository is not for training purely for inference.
