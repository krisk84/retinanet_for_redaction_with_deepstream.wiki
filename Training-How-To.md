Want to try training yourself?

On your training machine with one or more Nvidia GPUs, clone this repo. Note that my fork of retinanet-examples is included so you don't need to clone that separately.

If you have > 1 TB of free disk space and want to download the entire Open Images dataset and convert to JSON yourself:

1. Check the paths in run.sh
2. Run `./run.sh`

If you have less disk space and/or time AND don't need to modify the dataset you can download my open_images dataset (requires 100-300GB depending on how you want to get and extract the data). From inside retinanet-examples:

`./get_openimages.sh` 

Start the docker container:

`docker run -it --gpus all --rm --ipc=host -v $DATA_DIR:/data -v $WORKING_DIR:/src -w /src nvcr.io/nvidia/pytorch:19.09-py3`

Skim through `train.sh` to check batch parameters, iterations, etc.

Begin training:

`./train.sh`