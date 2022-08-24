# Picasso
Android's version of Kingfisher

## Loading from a URL
```
val imageView = findViewById<ImageView>(R.id.beerImageView)

Picasso.get()
    .load(anyUrl())
    .resize(50, 50)
    .centerCrop()
    .placeholder(anyPlacerholderImage())
    .error(anyErrorImage())
    .into(imageView)
```