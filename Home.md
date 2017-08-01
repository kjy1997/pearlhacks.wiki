# Create Pull Request Experience in Visual Studio IDE
#### Authors: ####
Explorer interns on VS IDE DevOps, Shelby Bice, Angel Kou and Keaton Bonds
#### Mentors: ####
Jeff Kelly, Mark Wilson-Thomas, Kate Maroney, Chris Mann

# Overview
Creating pull requests is a common practice for many Visual Studio users from different companies. As of now, the process of creating pull requests has been entirely on the web which is inconsistent from the VS workflow. Our extension brought pull request creation process into VS IDE and it is integrated with Continuous Code Analysis Tools from another Visual Studio experience.

# Project Documentation

## Project Structure
* ### Controls ###
  + #### ViewModel ####
    - CreatePullRequestViewModel.cs
    - ViewModelBase.cs
  + NewPRToolWindow.cs
  + NewPRToolWindowControl.xaml
    - NewPRToolWindowControl.xaml.cs
* ### ErrorHandling ###
  + DisplayableError.cs
  + ErrorManager.cs
  + LinkMessageToVisibilityConverter.cs
* ### Repo ###
  + #### Helper ####
    - LookupUtils.cs
  + ClientContext.cs
  + HttpLogger.cs
  + IRepoConnection.cs
  + VSTSRepoConnection.cs
* ### TeamExplorer ###
  + #### Base ####
    - ServiceProvideBase.cs
    - TeamExplorerBase.cs
    - TeamExplorerBaseSection.cs
  + #### CreatePROverrideSection ####
    - CreatePROverrideSection.cs
  + #### Notifications ####
    - CreatePRNotificationInjection.cs
  + LocalUtils.cs
* ### Telemetry ###
  + TelemetryLogger.cs

## Document Details

