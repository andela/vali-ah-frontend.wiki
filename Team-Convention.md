## Branch naming convention
`ft-user-signup-12345678`
`ch-setup-database-12345678`
`bg-fix-database-bug-12345678`

## PR title convention
`#12345678 Setup database using sequelize`, not `#12345678 Setup Database using Sequelize` or `#12345678 setup database using sequelize`

## Commit message convention
```
feat|chore|fix(<scope>): [commit summary in a few words] - Commit header. Should be less than or equal to 50 characters. Must be in lowercase and in an active voice e.g. `create database schema` instead of `created database schema`. The scope should be a "noun" e.g `database`, `authentication`, `comments` not `user signin and signup`. It should also be a maximum of 2 words.
Scope with more than 1 word should also have a dash between them, not space.
<!---New Line---!>
- commit body 1 in as many words as you want. The bulk of the commit description should be here. You can also have as many bullet points as you want. They must all be in lowercase expect abbreviations, class names etc. For instance, `- create JWT for users in User.js model`. Must also be in lowercase and in an active voice e.g. `- create JWT for users in User.js model` instead of `- created JWT for users in User.js model`.
<!---New Line---!>
[Finishes|Starts|Fixes [#StoryId]] - Commit footer.
```
e.g.
```
feat(authentication): implement user signup and sign in endpoints

- create user model
- create signup route
- create sign in route
- setup JWT token in authorization middleware

[Finishes #12345678]
```

## `.env` File Structure
We use the `sync-dotenv` package to sync our `.env` file with our `.env.example` file. This means that if our `.env` file isn't in the right format, every pull request will have an update to the `.env.example` file. Please use the format below as a guide o your `.env` file. Also, whenever a new variable is added, please update the document to reflect this change. The file should also be properly grouped as shown below:

```
DATABASE_URL=
DATABASE_TEST_URL=
NODE_ENV=
PORT=
SECRET_KEY=
FACEBOOK_APP_ID=
FACEBOOK_APP_SECRET=
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
TWITTER_API_KEY=
TWITTER_API_SECRET=
SESSION_SECRET=
SENDGRID_API_KEY=
SENDGRID_EMAIL=
SENDGRID_ACTIVATION_TEMPLATE=
```

## API Response Structure
N.B: Messages should be in `Sentence case` not `lowercase` as most people are not used to lowercased messages and this wastes review time.
### Success

```javascript
{
  "status": "success",
  "data": {...} | [...],
  "message": "Optional message"
}
```

### Error

```javascript
{
  "status": "error",
  "error": {
   message: "Error message",
   trace: "optional trace"
  },
}
```

## File imports
Leave a new line between relative and absolute imports with absolute imports coming first e.g

```javascript
import Sequelize from 'sequelize';
import fs from 'fs';
import path from 'path';

import { config, url } from '../sequelize';
import users from '../models/users';
```

## Whitespace
* Leave a new line before return statements e.g.

```javascript
export default (sequelize, DataTypes) => {
  const Bookmarks = sequelize.define(
    'Bookmarks', {
      id: {
        type: DataTypes.UUID,
        primaryKey: true,
        defaultValue: DataTypes.UUIDV4
      },
      articleId: DataTypes.UUID,
      userId: DataTypes.UUID
    }, {}
  );

  Bookmarks.associate = (models) => {
    Bookmarks.belongsTo(models.Users, {
      foreignKey: 'userId',
      onDelete: 'CASCADE'
    });
    Bookmarks.belongsTo(models.Articles, {
      foreignKey: 'articleId',
      onDelete: 'CASCADE'
    });
  };

  return Bookmarks;
};
```

* Declare variables at the beginning of a function, leave a new line, write your logic, leave a new line and write the return statement

```javascript
  async sendMail(type) {
    const payload = { ...type, read: false };

    this.emit('notificationSent', { type, payload });

    return { status: 'sent' };
  }
```

* Leave new lines around keys that occur multiple times in JSDoc. Also, leave new lines after function definitions

```javascript
  /**
   * Handles notification for account activation
   *
   * @class
   * @extends EventEmitter
   * @exports Notification – A notification instance to ensure singleton pattern
   *
   * @param {string} type - type of mail being sent.
   * @param {Array} payload - message data.
   *
   * @return {object} - status of event executed
   */
```

* Separate test logic with white space. Leave white space around `describe` blocks. Leave white space between `it` or `test` blocks

```javascript
  it('should not return stack trace with specified error for production', async () => {
    // declare and assign variables
    process.env.NODE_ENV = 'production';
    error.status = 403;

    // leave a new line and then create test logic
    errorHandler(error, request, response, next);

    // leave a new line and then check test result
    response.status.should.eql(403);
    response.body.status.should.eql('error');
    response.body.error.message.should.eql('Error');
    response.body.error.should.not.have.property('trace');
  });
  // leave a new line between test blocks

  it('should return stack trace with specified error for development', async () => {
    process.env.NODE_ENV = 'development';
    error.status = 403;

    errorHandler(error, request, response, next);

    response.status.should.eql(403);
    response.body.status.should.eql('error');
    response.body.error.message.should.eql('Error');
    response.body.error.should.have.property('trace');
  });

```

## JSDoc
* Primitive types e.g. string, boolean etc, should be in lowercase while object types e.g. Arrays and Objects should be in sentence case
* Doc should have a description e.g. `Handles notification for account activation`
* Function type should be declared e.g `@class` and `@function`
* There should be a new line before every JSDoc.

```javascript
  /**
   * Handles notification for account activation
   *
   * @class
   * @extends EventEmitter
   * @exports Notification – A notification instance to ensure singleton pattern
   *
   * @param {string} type - type of mail being sent.
   * @param {Array} payload - message data.
   *
   * @return {Object} - status of event executed
   */
```

* Return key must always be declared. Functions that don't return anything should return `void`. In javascript, functions return `undefined` by default, in our JSDoc, we'll call it `void`

```javascript
  /**
   ...
   *
   * @return {void} - undefined
   */
```
## Logic
* Comparing values to null

```javascript
if (createdUser === null)
```
and

```javascript
if (createdUser !== null)
```
make no sense except you want `undefined` to pass the test.

Use

```javascript
if (!createdUser)
```
and

```javascript
if (createdUser)
```
instead.

* Use destructuring as much as possible.
* Use optional chaining i.e `const error = response?.error?.message` instead if `const error = response && response.error && response.error.message`. If this doesn't work with our current babel configuration use this plugin, https://babeljs.io/docs/en/babel-plugin-proposal-optional-chaining.
* If something needs to be done before a value is inserted in the database, use hooks. For instance, encrypting passwords before inserting a user into the database can be done in a Sequelize hook.
* Error messages should be in Sentence case, not lowercase e.g `You are not yet registered` over `you are not yet registered`.
* Anything that takes in `request`, `response`, and `next` is a middleware, not a service.

## Miscellaneous
* All `async` functions must be in a `try/catch`. Also, use `async/await` throughout the codebase. `.then` isn't allowed.
* The `.env` file should be updated with most recent values before each commit. I don't want to see stripped values in the `.env.example` file.
* Codeclimate maintainability score should be taken into consideration for every PR raised. You are not allowed to ignore any file without my permission. You are also not allowed to ignore any error from Codeclimate itself. TLDR; Fix your Codeclimate warnings from your code.
