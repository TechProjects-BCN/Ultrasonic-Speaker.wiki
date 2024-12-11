The first cell, imports everything, so not much to say here. It does check if you have a GPU available for computing using it.

```
# For running inference on the TF-Hub module.
import tensorflow as tf

import tensorflow_hub as hub

# For downloading the image.
import matplotlib.pyplot as plt
import tempfile
from six.moves.urllib.request import urlopen
from six import BytesIO

# For drawing onto the image.
import numpy as np
from PIL import Image
from PIL import ImageColor
from PIL import ImageDraw
from PIL import ImageFont
from PIL import ImageOps

# For measuring the inference time.
import time

# Print Tensorflow version
print(tf.__version__)

# Check available GPU devices.
print("The following GPU devices are available: %s" % tf.test.gpu_device_name())
```

Next, we define two functions:
```
def display_image(image):
  fig = plt.figure(figsize=(20, 15))
  plt.grid(False)
  plt.imshow(image)
```
This displays the image using Matplotlib's pyplot. It defines the size of the display, removes the grid and shows it.

```
def download_and_resize_image(url, new_width=256, new_height=256,
                              display=False):
  _, filename = tempfile.mkstemp(suffix=".jpg") # Creates temporary file ending in .jpg
  response = urlopen(url) # Downloads the image
  image_data = response.read() # extracts the image
  image_data = BytesIO(image_data) # Converts it into numbers from bytes.
  pil_image = Image.open(image_data) # Creates an "image" using the PIL Library
  pil_image = ImageOps.fit(pil_image, (new_width, new_height), Image.LANCZOS) # Changes its size
  pil_image_rgb = pil_image.convert("RGB") # Converts it to use RGB (each pixel now is defined by a list of three numbers (Red, Green, Blue) with a number going from 0 to 255
  pil_image_rgb.save(filename, format="JPEG", quality=90) # Save a local copy of the image.
  print("Image downloaded to %s." % filename)
  if display:
    display_image(pil_image) # If possible, will display the image.
  return filename
```
Next, we define the path of the image we're gonna use. This can either be an online image (what is commented) or a local image (bottom line).
```
    #image_url = "https://upload.wikimedia.org/wikipedia/commons/6/60/Naxos_Taverna.jpg" 
    #downloaded_image_path = download_and_resize_image(image_url, 1280, 856, True)
    downloaded_image_path = "C:\\Users\\Joelg\\OneDrive\\Documents\\Joel\\3.Programming\\8. Artificial Intelligence\\4. Object Detection\\Tensorflow\\test.jpg" # CHANGE TO YOUR LOCAL PATH TO YOUR IMAGE!!!!!
```
Now, we are gonna download the model we're gonna use. There are lots of possible modules you can use, but each works slightly differently! You can either choose one locally or download it from the internet.
```
#module_handle = "https://tfhub.dev/google/faster_rcnn/openimages_v4/inception_resnet_v2/1"
module_handle = "https://kaggle.com/models/google/mobilenet-v2/frameworks/TensorFlow1/variations/openimages-v4-ssd-mobilenet-v2/versions/1"
#module_handle = "G:\\Other computers\\Main\\3.Programming\\8. Artificial Intelligence\\4. Object Detection\\Tensorflow\\model"
detector = hub.load(module_handle).signatures['default']
```
This just loads an image into tensorflow, to use in the AI model.
```
def load_img(path):
  img = tf.io.read_file(path)
  img = tf.image.decode_jpeg(img, channels=3)
  return img
```


Now the most important part, as this runs the model with the image you provided:
```
def run_detector(detector, path):
  img = load_img(path) # Loads the image into Tensorflow

  converted_img  = tf.image.convert_image_dtype(img, tf.float32)[tf.newaxis, ...] # Converts the numbers in the image into Float32 (a number like 0.2)
  start_time = time.time() # This is to measure how long it takes to run the model.
  result = detector(converted_img) # Runs the model with the image you provided.
  end_time = time.time() # Ending time

  result = {key:value.numpy() for key,value in result.items()} # Here it extracts the results from the model!
  
  # Now we just have a bunch of postprocessing and drawing the boxes.
  print("Found %d objects." % len(result["detection_scores"]))
  print("Inference time: ", end_time-start_time)
  #print(result["detection_boxes"])
  image_with_boxes = draw_boxes(
      img.numpy(), result["detection_boxes"],
      result["detection_class_entities"], result["detection_scores"])

  display_image(image_with_boxes)
```