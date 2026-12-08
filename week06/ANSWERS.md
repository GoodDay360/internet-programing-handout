# Week 6 Answers

## Part A: ValidationPipe options

- `whitelist`: extra fields would get through to the DTO.
- `forbidNonWhitelisted`: extra fields get removed silently, no 400. When I removed it, the error for `booked: 99` was gone and the field was just dropped.
- `transform`: the body stays plain JSON, not a `CreateEventDto` object.

## Questions

**1.** Yes. Idempotent means calling it many times leaves the server the same as calling it once. The first call deletes the event, the second changes nothing and just returns 404.

**2.** The browser blocks it, not the server. The server still answers, but the browser hides the response if the origin isn't allowed. curl isn't a browser so it doesn't check CORS.

**3.** Nest creates it when the app starts, from `providers` in `EventsModule`. Only one is created and it gets shared with every class that needs it.

**4.** The `ValidationPipe` in `src/setup.ts` (`whitelist` + `forbidNonWhitelisted`) returns 400 because `booked` is not in `CreateEventDto`. Without it, the client could set `booked` to anything.

**5.** The service is where the rules live, the controller only handles HTTP. The Vue form check is easy to skip with curl, so the server has to check it too.
