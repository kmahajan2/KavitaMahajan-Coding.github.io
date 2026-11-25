# Hello World!
[Flowers](https://drive.google.com/file/d/1qI9_9I5y8uGcBKoZHetAH3Dtf_-y0Qhe/view?usp=share_link)
## Goals
<iframe width="560" height="315" src="https://www.youtube.com/embed/cbhW4BXn2zU" title="YouTube video
player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-
in-picture; web-share" allowfullscreen></iframe>

## Machine Learning Research

## Describe how Teachable Machine uses machine learning to come up with solutions to an arbitrary problem
Teachable machine is a free Google tool that uses pre trained models that are already trained on general images, sound, visuals etc. Instead of creating a model from scratch, users can use supervised learning method to teach model custom features i.e. by providing labeled examples. The model learns by mapping the inputs to the labels provided. With this tool, one does not have to be educated on how to train a model from scratch, this approach opens door to everyone to play, try new ideas, find solutions to specific problems, experiment and much more.

## What application did you choose to create using Teachable Machine?
I chose to teach the machine how to recognize Thumb, Index, Middle and Ring finger

## What problem is it intended to solve?
Thumb, Index, Middle and Ring fingers play foundational role in sign language, many signs for letters and numbers rely on these fingers. Teaching the model to recognize different types of fingers is first step for the model to be trained in sign language. The same learning is also foundational for many video games.

## Why did you choose to create this application?
I was curious if the model will be able to recognize Index vs Ring figure since both are closer in make and length. I found the model struggles between middle and Ring finger; it is able to recognize Thumb almost 99% times and a good number of times the Index finger as well. 

## Provide the URL to your application or exported model created using Teachable Machine?
(https://teachablemachine.withgoogle.com/models/[...])
Script: 
<div>Teachable Machine Image Model - p5.js and ml5.js</div>
<script src="https://cdn.jsdelivr.net/npm/p5@latest/lib/p5.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/p5@latest/lib/addons/p5.dom.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/ml5@latest/dist/ml5.min.js"></script>
<script type="text/javascript">
  // Classifier Variable
  let classifier;
  // Model URL
  let imageModelURL = './my_model/';
  
  // Video
  let video;
  let flippedVideo;
  // To store the classification
  let label = "";

  // Load the model first
  function preload() {
    classifier = ml5.imageClassifier(imageModelURL + 'model.json');
  }

  function setup() {
    createCanvas(320, 260);
    // Create the video
    video = createCapture(VIDEO);
    video.size(320, 240);
    video.hide();

    flippedVideo = ml5.flipImage(video);
    // Start classifying
    classifyVideo();
  }

  function draw() {
    background(0);
    // Draw the video
    image(flippedVideo, 0, 0);

    // Draw the label
    fill(255);
    textSize(16);
    textAlign(CENTER);
    text(label, width / 2, height - 4);
  }

  // Get a prediction for the current video frame
  function classifyVideo() {
    flippedVideo = ml5.flipImage(video)
    classifier.classify(flippedVideo, gotResult);
    flippedVideo.remove();

  }

  // When we get a result
  function gotResult(error, results) {
    // If there is an error
    if (error) {
      console.error(error);
      return;
    }
    // The results are in an array ordered by confidence.
    // console.log(results[0]);
    label = results[0].label;
    // Classifiy again!
    classifyVideo();
  }
</script>
