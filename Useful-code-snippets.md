# Useful code snippets (pytorch)

## Preprocessing
To preprocess a time window of size w in a very simple way you can take the mean of the first half of the window and subtract it from the mean of the second half of the frame.
For an input tensor of shape (b, w, x, y) with batch size b, window size w and image sizes x and y, you can calculate these difference values using:

`y = torch.mean(x[:,:w//2, :, :], 1)`\
`x2 = torch.mean(x[:,w//2:, :, :], 1)`\
`x = (x2-x1).unsqueeze(1)`

In this way, you will receive a result of the shape (b, 1, x, y).


## Global max pooling (get from arbitrary shapes to fixed ones)
If you want to become agnostic of image sizes at the end of your model, you can use, e.g., global max pooling as a method to transform a tensor of the shape (b, c, x, y) with c input features per data point to a tensor of the shape (b, c):

`x = torch.max(x.view(*x.shape[:2], -1), dim=2)[0]`

## Save and load a pytorch model
This can be helpful to save an intermediate state of training or for submitting your trained model.
`torch.save(model.cpu().state_dict(), PATH)`\
`model.load_state_dict(torch.load(PATH))`
        




