## Introduction

Testing is the process of running a program with the goal of finding bugs. If the "testing" is successful, then we can be sure that the characteristics are fulfilled.

The advantages of having tests are:

- We know better the code and its impressions in other processes (*integration testing*).
- We reduce development time and review hours to find the "bug".

---

### Testing principles

1. All "tests" must be oriented to the requirements of the client or business.
2. The "tests" must establish, as a whole, the scope or critical points of an application.

There are 4 definitions in the tests:

- **Anomaly**, is a behavior that is not expected within the system.
- **Defect**, situation that can be reproduced and is known to cause system problems.
- **Failure**, inability of the system within the known images.
- **Error**, human action that generates defects in the system.

Example:

*We have an alarm clock that sounds its alarm every morning at 9 AM, but for a few days it no longer does, that is an anomaly, if it had arrived with a broken hand, it would be a defect, if it needs light to function and due to a storm the power goes out and it no longer works, it is failing and finally if you use your alarm clock to help you get back with your ex, it is a mistake.*

---

## Applying tests

> Note.
> The examples are applied along of this project to having a coverage over 90%.

[![codes](https://img.shields.io/badge/Test_codes-ECEFF4?style=for-the-badge&logo=Github&logoColor=2E3440)](https://github.com/Three-Points/zentrity/tree/development/test)

### Unit tests

Unit tests are the basic level, limited to the application resource. They consist of the individual tests of methods and functions of classes, components or modules.

For this focus, we will define unit test on `ErrorServer.controller` file.

Here, we will center on cover our error codes and default messages since we are define the next in file `ErrorServer.controller.test.ts`:

```TS
import ErrorServer from '@controllers/ErrorServer.controller'

const _error = jest.fn((type) => {
    throw new ErrorServer(type, 'An error ocurred!!')
})
```

Above, we inspect a definition on our instance of Error class with the purpose of inspect the definition.

Then, we will define the high level wrapper:

```TS
describe('ErrorServer Unit Test', () => {
  // TODO: our future tests
})
```

> *A block of `describe` works good when we are trying to wrap a pool of unit test cases.

And finally, we assign specific test:

```TS
    it('object should be a valid definition', async () => {
        const error = new ErrorServer('SERVER')
        expect(error).toEqual(
            expect.objectContaining({
                code: expect.any(Number),
                message: expect.any(String),
                error: expect.any(String),
            })
        )
    })
    it('call to ErrorServer if an error SERVER occurs', async () => {
        expect(() => _error('SERVER')).toThrow(ErrorServer)
    })
```

### Funcional test

Focused on the requirements of an application, they validate the output of an action and do not stop to review intermediate states of a system.

For this, we will define a pool of test to ensure our singleton pattern for connecting to database.

Our focus is around of get a low level definition like a `findUnique` functions of Prisma ORM.

```TS
describe('MongoDB Unit Test', () => {
    const _client = new Prisma('post')
    test('should define a findUnique promise', () => {
        expect(_client.findUnique({})).toBeDefined()
    })
})
```

### Integration test

Integration tests verify that the different modules or services work for their purpose.

In this section, we will use a specific library named `supertest`.

> Supertest is a library to provide a high-level abstraction for testing HTTP.

For integration test, we need to follow 3 steps:

1. Create a connection to server
```TS
import supertest from 'supertest'
import server from '@src/server'

const request = supertest(server)
```
2. Create a mock response
```TS
let adminToken: string
const userResponse = {
    id: 1,
    name: 'Emmanuel',
    email: 'rorem.94@gmail.com',
    password: 'iuPDQZ2oQt',
    bio: 'A little bio description',
    createdAt: '2022-05-06T15:00:35.469Z',
    updatedAt: '2022-05-06T15:00:35.469Z',
}
```
3. User `beforeAll` hook to login and get a JWT authorization token.
```TS
beforeAll(async () => {
    await request
        .post('/api/login')
        .send({
            email: 'gcluley0@cafepress.com',
            password: 'dj61lZ',
        })
        .then(({ body }) => (adminToken = body.token))
})
```

And finally, we add our assertions with its respective expect.
```TS
describe('PATCH /api/user', () => {
    jest.spyOn(Prisma.prototype, 'update')
        .mockImplementationOnce(() => Promise.resolve())
        .mockImplementationOnce(() => Promise.resolve(userResponse))
    it('should return 200 OK', async () => {
        const { status } = await request
            .patch('/api/user')
            .send({
                bio: 'Another description',
            })
            .set('Authorization', userToken)
        expect(status).toBe(200)
    })
})
```
