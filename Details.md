This project is [Yoeman](https://yoeman.io) Generator with CI/CD for [Microsoft Bot Framework](http://botframework.com) a.k.a BotBuilder.
It started with a fork from [DarqueWarrior/generator-team](https://github.com/DarqueWarrior/generator-team) where [Donovan Brown](https://twitter.com/DonovanBrown) created an awesome yoeman generator for several languages and DevOps targeting different platforms.
Based on this [yo team](http://donovanbrown.com/post/yo-Team) yoeman generator, I had the need to be able to speed up project kickoffs with botbuilder.

> **CSE** stands for *Commercial Software Engineering*, the best team in Microsoft! :)

With Donovan's efforts in *yo team*, this projects inherit great features out of the box. The reflex of learning the true power of Yeoman. Also, this is a clear example how *open source* makes life easier for everyone!

- Better validation: **yo csebot**, inherits the good validation for the excited users.
- Improved Data Entry: Don't type values, instead select them from a list. Ex:agent queues or Azure subscription
- Sub Generators: Also inheriting from *yo Team*, you can run single sub generators:
   - **azure**: creates an Azure Service Endpoint
   - **build**: creates a CI build
   - **git**: clones the Git repo and adds & commits the initial files
   - **bbv3-csharp**: scaffolds a Csharp (C#) Bot Framework application ([Botbuilder SDK v3.x](https://github.com/Microsoft/BotBuilder/releases))
   - **bbv3-node**: scaffolds a Node.js Bot Framework application ([Botbuilder SDK v3.x](https://github.com/Microsoft/BotBuilder/releases))
   - **bbv3-typescript**: scaffolds a Typescript Bot Framework application ([Botbuilder SDK v3.x](https://github.com/Microsoft/BotBuilder/releases))
   - **pipeline**: creates a CI build and CD release
   - **project**: creates the team project
   - **release**: creates a release

And it adds a few new features:
- [AppInsight](https://azure.microsoft.com/en-us/services/application-insights/) is configured out of the box. AppSettings are created and fulfilled in deployed Azure App Services.
- Bot storing state with [Bot Builder SDK Azure Extensions](https://github.com/Microsoft/BotBuilder-Azure), namely with [Azure Table Storage]. AppSettings, also created and fulfilled in deployed Azure App Services.

 
You can get a list of all the sub generators by using the follow command
yo -help