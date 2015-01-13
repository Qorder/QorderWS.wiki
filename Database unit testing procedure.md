To begin with, our test file must extend DBTestCase.
The testDAO implementation and the testDataSource(db) must be injected into the test(see text-context.xml for bean declerations).
getDataSet() must be implemented and contain the following:
`return new FlatXmlDataSetBuilder().build(new FileInputStream("src/test/java/com/qorder/qorderws/dao/myTestData.xml"));`
***
_That's the test data we will be inserting in our db before every test_ .
***
Then we have to make junit insert data in our DB before every test. Implement setUp() as follows:
`IDatabaseConnection connection = new DatabaseDataSourceConnection(dataSource);`
`DatabaseOperation.CLEAN_INSERT.execute(connection, getDataSet());`
***
Implementing the tearDown() method is not necessary.
***
**WARNING: if an item is inserted manually(by calling dao.save), thus incrementing the id, the latter will be "consumed".** IDs will be reset only when the table is dropped and recreated.
***
Tests now run on HSQLDB (in-memory db) while the main part is independent from this "test" configuration.
***
Happy testing.