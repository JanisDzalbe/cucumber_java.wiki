## Setting up project using IntelliJ IDEA
### Cloning project
1. Open IntelliJ IDEA
2. Create new project from GIT repository
* If no project is opened, then
Select "Projects" and then "Get from VCS"

![New Project from Welcome screen](https://github.com/JanisDzalbe/selenium_java/blob/main/img/setup/new_project_get_from_vcs.png)

* If existing project is opened, then
Select "File" -> "New" -> "Project from Version Control..."

![New Project from Development screen](https://github.com/JanisDzalbe/selenium_java/blob/main/img/setup/new_project_get_from_vcs_2.png)

3. Set "URL" and "Directory" for the project
* Use `https://github.com/JanisDzalbe/cucumber_java.git` for "URL"

![Creating project from Git repo](https://github.com/JanisDzalbe/cucumber_java/blob/main/img/setup/copy_clone_url.png)

![Creating project from Git repo](https://github.com/JanisDzalbe/cucumber_java/blob/main/img/setup/new_project_from_vcs_popup.png)

4. Select "Clone"
* Select how to open project if asked - "This Window" or "New Window" (presence of this pop-up is controlled by user settings)

### Setting up Java and libraries
1. Select "File" -> "Project Structure..."

![Open Project Structure](https://github.com/JanisDzalbe/selenium_java/blob/main/img/setup/open_project_structure.png)

2. Set Project SDK.
*Has to be at least Java 1.8 and Project language level at least 8*

![Project Structure](https://github.com/JanisDzalbe/cucumber_java/blob/main/img/setup/intellij_project_sdk.png)

### Install dependencies
1. On right side, select "Maven" (letter 'm')
2. Select "Reload All Maven Projects"

![Reload All Maven Projects](https://github.com/JanisDzalbe/selenium_java/blob/main/img/setup/maven_reload_all.png)

### Add plugins
To handle syntax correctly in IntelliJ, we need to install 2 plugins
1. Select "File" -> "Plugins..."

![IntelliJ plugins](https://github.com/JanisDzalbe/cucumber_java/blob/main/img/setup/intellij_plugins.png)

2. Search for "cucumber" and then install "Cucumber for Java"

![Cucumber for Java plugin](https://github.com/JanisDzalbe/cucumber_java/blob/main/img/setup/intellij_plugins_cucumber.png)

3. Search for "gherkin" and then install "Gherkin"

![Gherkin plugin](https://github.com/JanisDzalbe/cucumber_java/blob/main/img/setup/intellij_plugins_gherkin.png)

4. Restart IntelliJ IDEA (this ensures that plugins are correctly loaded)

### Driver setup

See [WebDriver Setup](https://github.com/JanisDzalbe/cucumber_java/wiki/WebDriver-Setup)
