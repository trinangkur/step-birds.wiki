1. **Using a framework for writing queries -** 
For now we are using string templates to write queries. Which will keep increasing as we add more features.

2. **Set up our editor convention -**
Due to having different prettier settings in different dev’s editor we are facing unnecessary conflicts only for spaces.

3. **Avoiding repetition in css-**
We have redundancy in css which is making UI inconsistent.

4. **Avoiding repetition in frontend js code-**
In the frontend and pug there are repetitions for creating the same elements.

5. **Redundant Data store method-**
Problem: Some methods in the data store have the same behaviour.

6. **Checking for required parameters in handlers-**
We are assuming that required parameters are sent to handlers right now.

7. **Restructuring the tests-**
There are large expected objects in our test files that’s making our tests messy.
