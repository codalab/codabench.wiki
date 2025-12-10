# The wiki has moved ! 
# This wiki is no longer maintained. Please go to the new link for an updated wiki : [https://docs.codabench.org](https://docs.codabench.org)


- [The wiki has moved !](#the-wiki-has-moved-)
- [This wiki is no longer maintained. Please go to the new link for an updated wiki : https://docs.codabench.org](#this-wiki-is-no-longer-maintained-please-go-to-the-new-link-for-an-updated-wiki--wikicodabenchorg)
- [Overview](#overview)
- [Show Public Queues](#show-public-queues)
- [Create Queue](#create-queue)
- [Action Buttons](#action-buttons)
  - [Eye Icon](#eye-icon)
  - [Document Icon](#document-icon)
  - [Edit Icon](#edit-icon)
  - [Trash Icon](#trash-icon)
- [Compute workers setup](#compute-workers-setup)

# Overview
The queue management page lists all queues you have access to, and optionally all current public queues. 

For queues you've created, it will also show options for editing, deleting, copying and displaying the broker URL. 

You can also create new queues from this page. You can use the [server status page](https://github.com/codalab/codabench/wiki/Server-status-page) to have an overview of the submissions made to a queue you own.


![wip_codalab_v2_q_mgmt](https://user-images.githubusercontent.com/28552312/71212869-0dfece00-2267-11ea-9971-e5a13b65ea0a.png)


1) [Show Public Queues](https://github.com/codalab/competitions-v2/wiki/Queue-Management#show-public-queues)
1) [Create Queue](https://github.com/codalab/competitions-v2/wiki/Queue-Management#create-queue)
1) [Action Buttons](https://github.com/codalab/competitions-v2/wiki/Queue-Management#action-buttons)
   - Eye Icon
   - Document Icon
   - Edit Icon
   - Trash Icon


# Show Public Queues
Enabling this checkbox will display public queues as well as queues you organized, or have been given access to. You will not be able to edit them, but you can view queue details and copy the broker URL.

# Create Queue
Clicking this button will bring up a modal with the queue form.

![image](https://user-images.githubusercontent.com/28552312/71212939-371f5e80-2267-11ea-9531-1efd4f55f229.png)

The following fields are present:
- Name: The name of the queue
- Make Public: If checked, this queue will be available for public use.
- Collaborators: A multi-select field that you can search for users by username or email. These will be people who have access to your queue.

# Action Buttons

## Eye Icon
Clicking this button will show you details about your queue such as the Broker URL and Vhost name. 

## Document Icon
The document icon is used to copy the broker URL to your clipboard with one-click.

## Edit Icon
The edit icon brings up the queue modal/form for editing the current queue.

## Trash Icon
The trash icon deletes the current queue. There will be a confirmation dialogue. Once this is done your queue is gone forever so be careful.

--- 

# Compute workers setup

See **[compute worker management and setup](https://github.com/codalab/codabench/wiki/Compute-Worker-Management---Setup)** for more information about workers configuration.

Internal and external compute workers can be linked to Codabench competitions. The queues dispatch the jobs between the compute workers. Note that a queue can receive jobs (submissions) from several competitions, and can send them to several compute workers. The general architecture of queues and workers can be represented like this:

![codalab_workers_architecture](https://github.com/codalab/codabench/assets/11784999/4ad333ae-4d22-49e8-82be-757ea0423642)
