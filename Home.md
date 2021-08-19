# How to add images in GitHub's wiki page if you don't want to store the images in your repository?

**Do this simple trick:**

1. Go to any repo and try to create a New Issue.
1. Drag and drop your image (the one you want to add) into the text box.
1. It will convert the image to **code**.
![screengrab 3](https://user-images.githubusercontent.com/83396215/129989042-b9728ca3-c516-4a46-ab65-9229fe344326.GIF)
1. Copy the code and paste it where you want to insert the image - wiki page in this case.
1. Discard the issue once you have the code.
1. If you want to adjust the image size, apply the following HTML tag to your image:  
```html
<img src="your image url" alt="your alt text" width="600" height="250">
```
  * You can get the url from the **code**. 
<img src="https://user-images.githubusercontent.com/83396215/129989042-b9728ca3-c516-4a46-ab65-9229fe344326.GIF" alt="screengrab 3" width="600" height="250">