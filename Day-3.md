1. Considering the fact that we are going to make the virtualisation testing environment construction available through an endpoint, is is better to alter the repo to get all the configurations from one file, rather than multiple xml files as of now? or we shall just send the absolute path of the folder containing all the generated xml files for the new testing environment?

2. Issue -> If more than one environment is using the same server (e.g. Apache) it will generate only one entry in the docker-compose. Furthermore, no docker file is generated for the other than first pair of apache+php. Also site-enabled configuration is merged in the first apache folder 

3. Why do we generate one selenium container for each environment? 

4. The problem that generates issue 2 is again a form of cache, “if (isset($this->cache[$service][$version])” in the getService method from the ServiceFactory class. We need several apache containers, all with the latest versions of apache, but running different versions of php. The cache does not account the version of php, therefore, the first configuration in cached and the others are ignored. 

5. One more issue, each apache server, contains a copy of the html code of the first apache environment. 
￼
6. I have pushed the code to my own fork of the virtualisation repo. Here is the actual commit: https://github.com/isacandrei/virtualisation/commit/3ee260e589b5fc5873924e07f749085ec8daf120 . How would you like to proceed with handling the github flow for this repo? Is it ok to use my own fork and get the code to a specific branch of the main repo through pull requests? Or any other way you prefer, I can adapt. :smile:
