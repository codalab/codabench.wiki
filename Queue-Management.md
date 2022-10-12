# Overview:
The queue management page lists all queues you have access to, and optionally all current public queues. For queues you've created, it will also show options for editing, deleting, and copying and displaying the broker url. You can also create new Queues from this page.


![wip_codalab_v2_q_mgmt](https://user-images.githubusercontent.com/28552312/71212869-0dfece00-2267-11ea-9971-e5a13b65ea0a.png)


1) [Show Public Queues](https://github.com/codalab/competitions-v2/wiki/Queue-Management#show-public-queues)
1) [Create Queue](https://github.com/codalab/competitions-v2/wiki/Queue-Management#create-queue)
1) [Action Buttons](https://github.com/codalab/competitions-v2/wiki/Queue-Management#action-buttons)
   - Eye Icon
   - Document Icon
   - Edit Icon
   - Trash Icon


## Show Public Queues
Enabling this checkbox will display public queues as well as queues you organized, or have been given access to. You will not be able to edit them, but you can view queue details and copy the broker url.
If you need to copy the broker url into the .env file of an external compute worker, you may need to replace the destination host '@rabbit:port' with the network name and rabbit port of your instance (like codabench.org:port).

## Create Queue
Clicking this button will bring up a modal with the queue form.

![image](https://user-images.githubusercontent.com/28552312/71212939-371f5e80-2267-11ea-9531-1efd4f55f229.png)

The following fields are present:
- Name: The name of the queue
- Make Public: If checked, this queue will be available for public use.
- Collaborators: A multi-select field that you can search for users by username or email. These will be people who have access to your queue.

## Action Buttons

### Eye Icon
Clicking this button will show you details about your queue such as the Broker URL and Vhost name. 

### Document Icon
The document icon is used to copy the broker url to your clipboard with one-click.

### Edit Icon
The edit icon brings up the queue modal/form for editing the current queue.

### Trash Icon
The trash icon deletes the current queue. There will be a confirmation dialogue. Once this is done your queue is gone forever so be careful.