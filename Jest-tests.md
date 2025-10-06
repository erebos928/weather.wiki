## Jest tests
Unit and integration tests are done by Jest library.
For every test object i.e. controller, service or dao there is a corresponding test file. For example, weather.service.js has a test file named weather.service.test.js.
The format general of tests is like following:
  ```javascript
  beforeAll(fn_setup_operations);
  test('test description', () => {
          test_operations;
          expect(object).not.toBe(null);//assertions
          
  }
  afterAll(fn_teardown_operations)
  ```
For example the following is test unit for service functions:
```javascript
const temperature = require("../models/temperature");
beforeAll(async () => {
    mongoServer = await MongoMemoryServer.create();
    await mongoose.connect(mongoServer.getUri(), {
      useNewUrlParser: true,
      useUnifiedTopology: true,
    });
  });
  afterAll(async () => {
    await mongoose.disconnect();
    await mongoServer.stop();
  });
  test("service save temperature test", async () => {
  const params = {
    date: "2025-02-03",
    max_temp: 21,
    min_temp: 2,
    city: "Hunululu",
    province: "ZZZ",
  };
  const temp = await service.createTemprature(params);
  const found = await temperature.findOne({ province: "ZZZ" });
  expect(found).not.toBeNull();
  expect(found.city).toBe("Hunululu");
  
});
  test("service hottest city", async () => {
  const params = {
    date: "2025-02-03",
    province: "ZZZ",
  };
  try{
  await temperature.insertMany([{max_temp:25,min_temp:-2,date:'2025-02-03',province:'ZZZ',city:'Jabolgha'}]);
  const found = await service.getHottestCity(params);
  expect(found).not.toBeNull();
  expect(found.city).toBe("Jabolgha");
  }
  catch(error){
    console.log(error);
  }
});
```