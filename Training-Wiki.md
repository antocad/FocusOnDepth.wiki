Welcome to the training wiki! Please carefully read the document to understand how to run a training using our code

Our config file is divided into **3** parts. 
+ **General**: That goes over the general parameters of the model and the training procedure
+ **Dataset**: This section will contain all the necessary information for a correct dataset loading
+ **wandb**: Wandb paramters for visualizing the results (recommended)

## General paramters

| Variable Name  | Explanation | Possible values |
| ------------- | ------------- | ------------- |

## Dataset parameters

| Variable Name  | Explanation | Possible values |
| ------------- | ------------- | ------------- |

## Wandb parameters

In order to visualize correctly the training procedure, we recommend you to create an account on [wandb](www.wandb.ai) before running the script.

| Variable Name  | Explanation | Possible values |
| ------------- | ------------- | ------------- |
| ```enable``` | Enable the wandb monitoring, we recommend you to enable this parameter for a better training experience | ```true``` or ```false``` |
| ```username``` | Your username on wandb | |
| ```images_to_show``` | Number of images to show at the end of each epoch, to visualize the results on wandb | any integer < 10 |
| ```im_h``` | Height of the images during visualization | |
| ```im_w``` | Width of the images during visualization | |