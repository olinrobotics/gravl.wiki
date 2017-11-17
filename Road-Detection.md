The format of this will discuss a filter, with the least flattering image followed by the most flattering image.

```python
    def recognize_road(self, img):
        img = img[300:964, :]  # Cut out the sky
        return blurred
```

I tried to using gaussian blur to squash noisy edges, but the edges that we want for the road do not exist in the first place. So not only did the gaussian blur visually make no impact, it made no meaningful progress as far as canny edge is concerned.

I also tried using equhist, which enhances contrast. Though it made the picture more contrasted and pleasant for us to see, it made no difference as far as other filters were concerned.