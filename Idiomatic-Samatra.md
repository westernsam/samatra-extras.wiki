Samatra does not wish to be dogmatic. If you find value in using any code then use it as you wish with our blessing. These following are patterns we've found useful. If you have others we'd love to hear them. 

### Use Either to propagate errors
We've followed the pattern described [here](https://typelevel.org/cats/datatypes/either.html#either-in-the-small-either-in-the-large) for error propagation. Either's are nice, but I like stack traces too, so the PrintStackTrace trait exists so that your Error types can wrap exceptions from the edges of your system and print stack traces in logs. Don't forget to include an [error page handler to log errors](Samatra-Cookbook#error-pages). Enough talk, let's see the code:
```scala
```

### Use FutureEither (EitherT) to propagate errors _in the future_

### Avoid cake

### View model builder pattern

### Testing