To add new modules to `fuse-cdm`:

1. Add the relevant classes/methods to `main.py`. 
2. Update the callers to call from `fuse-cdm` instead.
    1. Update `requirements.txt` with the latest version of `fuse-cdm`.
    2. Import the relevant module from `fuse-cdm`.
    3. Replace the calls to the module with calls to the fuse-cdm module.

Redeploy the services with updated version of fuse-cdm by following instructions to stop and start the containers as per the respective docs.