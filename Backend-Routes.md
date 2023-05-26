# HTML
- `GET /` - `StaticPagesController#FrontEndIndex`
# API Endpoint
### `users`
- `POST /api/users` - sign up
### `session`
- `GET /api/session` - rerender session
- `POST /api/session` - login session
- `DELETE /api/session` - logout session
### `carted_game`
- `GET /api/users/#id/carted_game` - return games in user's cart(require login)
- `EDIT /api/users/#id/carted_game` - edit game in user's cart(require login)
- `DELETE /api/users/#id/carted_game` - remove game in user's cart(require login)

### `games`
- `GET /api/games` - return all games name
- `GET /api/games/:game_id` - return specific game infos

### `reviews`
- `POST /api/reviews` - return games in user's cart(require login)
- `EDIT /api/reviews/:id` - edit a review for a game(require login)
- `DELETE /api/reviews/:id` - remove a review for a game(require login)


