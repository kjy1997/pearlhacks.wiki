# Create Pull Request Experience in Visual Studio IDE
#### Authors: ####
Explorer interns on VS IDE DevOps, Shelby Bice, Angel Kou and Keaton Bonds
#### Mentors: ####
Jeff Kelly, Mark Wilson-Thomas, Kate Maroney, Chris Mann, Ahmed Metwally

# Overview
Creating pull requests is a common practice for many Visual Studio users from different companies. As of now, the process of creating pull requests has been entirely on the web which is inconsistent from the VS workflow. Our extension brought pull request creation process into VS IDE and it is integrated with Continuous Code Analysis Tools from another Visual Studio experience.

# Project Documentation

## Project Structure
* [CreatePRPackage.cs](#createprpackage)
* ### Controls ###
  + #### ViewModel ####
    - [CreatePullRequestViewModel.cs](#createpullrequestviewmodel)
    - [ViewModelBase.cs](#viewmodelbase)
  + [NewPRToolWindow.cs](#newprtoolwindow)
  + [NewPRToolWindowControl.xaml](#NewPRToolWindowControl.xaml)
    - [NewPRToolWindowControl.xaml.cs](#NewPRToolWindowControl.xaml.cs)
* ### ErrorHandling ###
  + [DisplayableError.cs](#displayableerror)
  + [ErrorManager.cs](#errormanager)
  + [LinkMessageToVisibilityConverter.cs](#linkmessagetovisibilityconverter)
* ### Repo ###
  + [ClientContext.cs](#clientcontext)
  + [HttpLogger.cs](#httplogger)
  + [IRepoConnection.cs](#irepoconnection)
  + [VSTSRepoConnection.cs](#vstsrepoconnection)
* ### TeamExplorer ###
  + #### Base ####
    - [ServiceProvideBase.cs](#serviceproviderbase)
    - [TeamExplorerBase.cs](#teamexplorerbase)
    - [TeamExplorerBaseSection.cs](#teamexplorerbasesection)
  + #### CreatePROverrideSection ####
    - [CreatePROverrideSection.cs](#createproverridesection)
  + #### Notifications ####
    - [CreatePRNotificationInjection.cs](#createprnotificationinjection)
  + [LocalUtils.cs](#localutils)
* ### Telemetry ###
  + [TelemetryLogger.cs](#telemetrylogger)

## Document Details
### CreatePRPackage
+ CreatePRPackage instance
+ Initialize notification injection
### CreatePullRequestViewModel
+ View Model of the Create PR form. 
  - Populate, reset and clear the form
+ Load basic information from VSTS API for Create PR form asynchronously such as: 
  - branches on the repo
  - reviewers under one VSTS account
  - work items assigned to me.
+ Send information to VSTS
  - View model on creating pull request button

### ViewModelBase
+ Base class for all view model classes(right now there is only one), providing support for property change notifications
### NewPRToolWindow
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
### DisplayableError
  + Generic class object that defines a displayable error in this project
### ErrorManager
  + Holds errors occurred in the form and provide them to the goldbars in VS
    - Post error
    - Fatal error
### LinkMessageToVisibilityConverter
  + Display links in an error message notification if there is a link passed. 
### ClientContext
  + Configuration data for current VS client who is logged in:
    - VssCredentials
    - URI
    - Properties
    - VssConnection
### HttpLogger
  + HttpLogger for ClientContext
### IRepoConnection
  + Interface for VSTSRepoConnection
### VSTSRepoConnection
  + Initialize and authenticate VSTS connection
  + Fetch branches, team members data and create pull request to VSTS asynchronously
### ServiceProvideBase
  + ServiceProvider for TeamExplorer base model
### TeamExplorerBase
  + Set TeamExplorer context and service provider
### TeamExplorerBaseSection
  + Create an invisible section on TeamExplorer PullRequest page 
### CreatePROverrideSection
  + Override New pull reqeust button in TeamExplorer PullRequest page
### CreatePRNotificationInjection
  + Inject notifications into VS goldbars for:
    - Error messages
    - Success messages
    - Transient message after pushing a branch
### LocalUtils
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
### TelemetryLogger
  + Recording telemetry for all error cases and some click events
