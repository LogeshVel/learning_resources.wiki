![image](https://user-images.githubusercontent.com/69865283/209048590-c26475c7-cd4b-4f3c-97df-4720cb4252ae.png)

# Lookaround

[Lookaround - Link](https://www.regular-expressions.info/lookaround.html)

![image](https://user-images.githubusercontent.com/69865283/226116414-dadc5052-4299-415e-b2fd-2ea77b5fdafc.png)

![image](https://user-images.githubusercontent.com/69865283/226117004-834ea426-d51b-4599-ba7b-3054855c7913.png)

In Atomic groups the backtracking is disabled that means it checks for the first condition in the string if that fails it will never back and try the second option from the start.

![image](https://user-images.githubusercontent.com/69865283/226117099-c928a73a-b0da-4af0-8acd-06058d8cc5e0.png)

![image](https://user-images.githubusercontent.com/69865283/226117133-5b51772d-e8c8-4f8e-a6f8-9473eac9884d.png)

Here it matches ```foos``` but it also should match ```foots``` as per the basic regex understanding but due to the atomic group disabled the backtracking its not able to do that. so it failed to match **foots** once __foo__ match is failed in __foots__

# Non Capturing group

Basically _()_ in regex will group if the match is found. but using _(?:)_ even though the match is found it will not group.

![image](https://github.com/LogeshVel/learning_resources/assets/69865283/88c3dffd-6854-43de-a467-6383d9ef9c2e)

![image](https://github.com/LogeshVel/learning_resources/assets/69865283/445bcbc6-282c-471c-9093-b60c2733ad57)





