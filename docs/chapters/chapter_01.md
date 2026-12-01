# Chapter 1: Setting up a new repository

## Creating a new repository

### Create a new repository from the template

In your web browser, browse to the [ELIXIR-TrP-LessonTemplate-zensical](https://github.com/elixir-europe-training/ELIXIR-TrP-LessonTemplate-zensical) repository on GitHub. Click the green **Use this template** button on the top right.

In the pop-up window:

   1. Choose an organisation where the repository will be hosted (typically elixir-europe-training)
   2. Enter a name for the new repository (keep in mind that this will be part of the URL)
   3. Decide if the repository should be Public (most likely) or Private
   4. Make sure to tick `Include all branches`
   5. Click **`Create repository from template`**

<figure>
    <img src="../assets/images/create_from_template.png" width="800"/>
</figure>

### Add collaborators

Go to settings and select `Collaborators and teams` under `Access` in the left side menu 

1. Click one of the green buttons `add people`  or `add teams`
2. Select a person or a team to invite
3. Selet the appropriate role 
4. Click `add user to this repository`

### Update the README.md

1. Go to the `<> Code` tab and click the README.md file
2. Add information about the new ELIXIR Lesson.

## Using github actions to deploy gh-pages

### Go to settings and select `pages` in the left side menu
       
<figure>
<img src="../assets/images/settings-pages.png" width="800"/>
</figure>

1. Under Build and deployment, set the source to `GitHub Actions`

 When the site is deployed, a box on top will display the url to the live site. This will only happen after the `render page` workflow has run (see below). 

### Go to Actions in the top menu -> General in the left side menu

<figure>
<img src="../assets/images/actions-workflow.png" width="800"/>
</figure>

1. Select the `render page` workflow in the left side menu
2. Click the `Run workflow` button

Once the workflow has run succesfully it will be indicated by a green circle with a white checkmark. Now you can go back to the step above to check that the page has been deployed. 

### Add URL to About section of the repository

1. Go to the `<> Code` tab and click the `About`settings wheel on the right side
    <figure>
  <img src="../assets/images/repo_about_settings01.png" width="800"/>
    </figure>
2. In the pop-up `Edit repository details`: 
    1. Tick the `Use your GitHub Pages website` to automatically fill the Website URL
    <figure>
  <img src="../assets/images/repo_about_settings02.png" width="600"/>
    </figure>
    3. Click `Save changes`


### Update site name, repository name and url in the mkdocs.yml file

1. Go to the `<> Code` tab and edit the mkdocs.yml file
2. Update the `site_name` tag at the top of the file to the name of your lesson.
3. Update the **Repository** section with the respective `repo_name`and `repo_url` of the lesson you have just created.
