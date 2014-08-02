### Warning:
![pic](https://cloud.githubusercontent.com/assets/6201009/3787202/c6ac9978-1a07-11e4-8e46-7fd4fcb74816.png)
### Translation:
A single vertex can be influenced by multiple bones at the same time.  Therefore a vertex may have several partial weights, where the weight is between 0 and 1 and determines what fraction of influence the bone has over it.  It only makes sense that the sum of the partial weights must equal 1 (or 100%).  Blender, however, does not restrict this, allowing for the possibility of 1.5 as a total weight.

This leads to underweight and overweight vertices.  Underweight vertices have a total weight less than 1 and overweight vertices have a total weight greater than 1.  CryEngine does not like underweight and overweight vertices, thus generating this warning.
### Solution:
![pic](https://cloud.githubusercontent.com/assets/6201009/3787286/6da6defa-1a0d-11e4-9fa6-c21c7a37c6aa.png)