# Create Pull Request Experience in Visual Studio IDE
#### Authors: ####
Explorer interns on VS IDE DevOps, Shelby Bice, Angel Kou and Keaton Bonds
#### Mentors: ####
Jeff Kelly, Mark Wilson-Thomas, Kate Maroney, Chris Mann, Ahmed Metwally

# Overview
Creating pull requests is a common practice for many Visual Studio users from different companies. As of now, the process of creating pull requests has been entirely on the web which is inconsistent from the VS workflow. Our extension brought pull request creation process into VS IDE and it is integrated with Continuous Code Analysis Tools from another Visual Studio experience.

# Project Documentation

## Project Structure
* [CreatePRPackage.cs](#CreatePRPackage.cs)
* ### Controls ###
  + #### ViewModel ####
    - [CreatePullRequestViewModel.cs](#CreatePullRequestViewModel.cs)
    - [ViewModelBase.cs](#ViewModelBase.cs)
  + [NewPRToolWindow.cs](#NewPRToolWindow.cs)
  + [NewPRToolWindowControl.xaml](#NewPRToolWindowControl.xaml)
    - [NewPRToolWindowControl.xaml.cs](#NewPRToolWindowControl.xaml.cs)
* ### ErrorHandling ###
  + [DisplayableError.cs](#DisplayableError.cs)
  + [ErrorManager.cs](#ErrorManager.cs)
  + [LinkMessageToVisibilityConverter.cs](#LinkMessageToVisibilityConverter.cs)
* ### Repo ###
  + [ClientContext.cs](#ClientContext.cs)
  + [HttpLogger.cs](#HttpLogger.cs)
  + [IRepoConnection.cs](#IRepoConnection.cs)
  + [VSTSRepoConnection.cs](#VSTSRepoConnection.cs)
* ### TeamExplorer ###
  + #### Base ####
    - [ServiceProvideBase.cs](#ServiceProviderBase.cs)
    - [TeamExplorerBase.cs](#TeamExplorerBase.cs)
    - [TeamExplorerBaseSection.cs](#TeamExplorerBaseSection.cs)
  + #### CreatePROverrideSection ####
    - [CreatePROverrideSection.cs](#CreatePROverrideSection.cs)
  + #### Notifications ####
    - [CreatePRNotificationInjection.cs](#CreatePRNotificationInjection.cs)
  + [LocalUtils.cs](#LocalUtils.cs)
* ### Telemetry ###
  + [TelemetryLogger.cs](#TelemetryLogger.cs)

## Document Details
### CreatePRPackage.cs
+ CreatePRPackage instance
+ Initialize notification injection
### CreatePullRequestViewModel.cs
+ View Model of the Create PR form. 
  - Populate, reset and clear the form
+ Load basic information from VSTS API for Create PR form asynchronously such as: 
  - branches on the repo
  - reviewers under one VSTS account
  - work items assigned to me.
+ Send information to VSTS
  - View model on creating pull request button

### ViewModelBase.cs
+ Base class for all view model classes(right now there is only one), providing support for property change notifications
### NewPRToolWindow.cs
+ Inherited from TeamExplorerPageBase for integrating with CCA
+ Initialize the tool window and attach the view model associated with Create PR window
+ Show and close Create PR tool window
+ GUID and TeampExplorerPageId
+ Dockable and multi instance
### NewPRToolWindowControl.xaml
+   XAML file for Create PR WPF form which is adjusted to VS style
### NewPRToolWindowControl.xaml.cs
+ Initialize CreatePRViewModel and set data context
+ Event handlers for user controls such as:
  - Create button
  - Refresh button
  - Cancel button
  - Sourch branch link
  - Multi-selector controls
### DisplayableError.cs
  + Generic class object that defines a displayable error in this project
### ErrorManager.cs
  + Holds errors occurred in the form and provide them to the goldbars in VS
    - Post error
    - Fatal error
### LinkMessageToVisibilityConverter.cs
  + Display links in an error message notification if there is a link passed. 
### ClientContext.cs
  + Configuration data for current VS client who is logged in:
    - VssCredentials
    - URI
    - Properties
    - VssConnection
### HttpLogger.cs
  + HttpLogger for ClientContext
### IRepoConnection.cs
  + Interface for VSTSRepoConnection
### VSTSRepoConnection.cs
  + Initialize and authenticate VSTS connection
  + Fetch branches, team members data and create pull request to VSTS asynchronously
### ServiceProvideBase.cs
  + ServiceProvider for TeamExplorer base model
### TeamExplorerBase.cs
  + Set TeamExplorer context and service provider
### TeamExplorerBaseSection.cs
  + Create an invisible section on TeamExplorer PullRequest page 
### CreatePROverrideSection.cs
  + Override New pull reqeust button in TeamExplorer PullRequest page
### CreatePRNotificationInjection.cs
  + Inject notifications into VS goldbars for:
    - Error messages
    - Success messages
    - Transient message after pushing a branch
### LocalUtils.cs
  + Getting information from TeamExplorer context such as:
    - Context
    - Current open repo
    - Check if repo has been cloned
    - Work items assigned to me
    - Current project open
    - Current URI
    - Current source branch
    - Uncommited changes
    - Unpushed changes
### TelemetryLogger.cs
  + Recording telemetry for all error cases and some click events
