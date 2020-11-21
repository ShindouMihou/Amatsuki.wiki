## Amatsuki, Searching For Stories.
There are two methods for searching for stories in Amatsuki, one is to provide a full URL of the story whilst the other utilizes the search function on ScribbleHub which is not really reliable but it does the job well, both methods still utilize both CompletableFuture and Optionals to perform their tasks asynchronously while making sure every method doesn't return a null.

#### Method One: Providing the Full URL of the story.

This method provides you an immediate result `Story` instead of a `StoryResult` containing all the information provided on the front page of the story, with the exception of the chapters.

Here is an example of the first method.

```java
public void get(String URL){
   // A simple function that retrieves data of the story from the URL and once finish, it will then hand an Optional<Story> which we will check
   // if the Optional is not empty, on further versions of Java, there is also a function called ifPresentOrElse.
   new Amatsuki().getStoryFromUrl(URL).thenAccept(result -> result.ifPresent(story -> System.out.println(story.getName)));
}
```

#### Method Two: Searching for a Story.

This method will provide you several `StoryResult` containing the short synopsis, medium thumbnail, URL of the story and the title of the story and a method to transform the class into a `Story` which is simply calling `getStoryFromUrl` with the URL of the story.

An example of this method:

```java
public void search(String keyword){
   // Same as the other one, except this one returns a List<StoryResult>
   new Amatsuki().searchStory("A Dream Foretold").thenAccept(result -> result.ifPresent(storyResults -> System.out.println(storyResults.get(0).getName()));
}
```