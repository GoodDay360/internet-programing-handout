# Week 5 Answers

## 1. Refresh on /events/2

In development, the Vite dev server answered. It has no file called /events/2, so it sends back index.html, and then Vue Router shows the right page. In production the server has to do the same: send index.html for any path that isn't a real file. If it doesn't, refreshing gives a 404.

## 2. Can a student still create an event?

Yes. The guard only runs in the browser, so a student can skip the app and send a POST /events request with curl or Postman. The server has to stop this by checking the user's role before it saves anything.

## 3. watch vs onMounted

When you go from /events/2 to /events/3, Vue reuses the same page component, so onMounted doesn't run again. The page would keep showing the old event. Watching the id loads the new event every time it changes, and immediate: true makes it run the first time too.

## 4. Why storeToRefs

If you write `const { events } = store`, you only copy the value as it is right now, so it stops updating. When the store loads the events, the page wouldn't change. storeToRefs keeps each value linked to the store, so the page still updates.

## 5. POST works but PATCH fails

The booking gets saved but the seat count doesn't go up, so the event looks like it has more free seats than it really does. Other people can then book those seats and the event gets overbooked. To avoid this, the server should do both steps in one request, inside a transaction, so either both happen or neither does.
