# Overview
Here is an advanced tutorial. If you are new to CodaBench, please refer to [get started tutorial](https://github.com/codalab/competitions-v2/wiki/Getting-started-with-Codabench) first.

In this article, I'm going to show you how to use the Codabench platform and create benchmark in two ways: Editor and Bundle.

Before proceeding to our tutorial, make sure you have registered for an account on the Codabench website.If not, please click on the link below to register!

[Codalab Competitions](https://www.codabench.org/)

The image below is an overview of the benchmark creation process
![image](https://user-images.githubusercontent.com/50364579/102429234-771d4b00-404d-11eb-9ec3-bc75d39d3194.png)

# Create Benchmark by Editor

In this chapter, I'll take you step by step through the Editor's approach to creating benchmark, including algorithm type and dataset type

## Create algorithm type benchmark

### Step 1: Click on Management in the top right corner of Codabench's home page under Competitions.
![image](https://user-images.githubusercontent.com/50364579/102429989-a9c74380-404d-11eb-8b99-9e7829fe8678.png)
When you click on it, you will see the screen as shown in the screenshot below.
![image](https://user-images.githubusercontent.com/50364579/102430225-b9468c80-404d-11eb-81f1-879138afad2c.png)

### Step 2: Click on the Create button in the top right corner of Competition Management.
![image](https://user-images.githubusercontent.com/50364579/102430591-d24f3d80-404d-11eb-8adf-1f562d2f9cb4.png)

### Step 3: Complete the Details tab content.

![image](https://user-images.githubusercontent.com/50364579/102431578-12aebb80-404e-11eb-8d07-d74e9de46280.png)

### Step 4: Complete the Participant Tab.

![image](https://user-images.githubusercontent.com/50364579/102431721-1d695080-404e-11eb-87a4-92a4b43b349c.png)

### Step 5: Complete the Pages Tab.

![image](https://user-images.githubusercontent.com/50364579/102431937-2c500300-404e-11eb-9a28-344f26d79013.png)

### Step 6: Complete the Phases Tab.

![image](https://user-images.githubusercontent.com/50364579/102432087-36720180-404e-11eb-9dda-a593d7a45af2.png)

![image](https://user-images.githubusercontent.com/50364579/102432234-40940000-404e-11eb-8a3d-1e72b2688267.png)

When you click on the Manage Tasks/Datasets button, you will see the screenshot shown below

Click the Add Dataset button in the diagram to upload the resource files needed to create the competition.

![image](https://user-images.githubusercontent.com/50364579/102432435-4d185880-404e-11eb-967f-1735f6a9f145.png)

Creating a phase will require a bundle of the following types (.zip format), I'll give you more details on how to write these bundle later.

Now you just need to have this concept in your mind

![image](https://user-images.githubusercontent.com/50364579/102432573-56092a00-404e-11eb-9788-512586edd693.png)

Here are the screenshots of the 5 types of bundles after they were uploaded

![image](https://user-images.githubusercontent.com/50364579/102432684-5e616500-404e-11eb-8b82-8ea332050cdf.png)

![image](https://user-images.githubusercontent.com/50364579/102432819-67523680-404e-11eb-9032-b725058ffa3c.png)

![image](https://user-images.githubusercontent.com/50364579/102432974-71743500-404e-11eb-95ef-84d39597a412.png)

![image](https://user-images.githubusercontent.com/50364579/102433142-7b963380-404e-11eb-9ad0-035eb60d7f64.png)

### Step 7: Complete the Leaderboard Tab.

![image](https://user-images.githubusercontent.com/50364579/102433276-84870500-404e-11eb-8638-60eeab21fe8d.png)

![image](https://user-images.githubusercontent.com/50364579/102433391-8c46a980-404e-11eb-871c-6d443be44062.png)

### Step 8: Save and Publish Benchmark

![image](https://user-images.githubusercontent.com/50364579/102433537-95377b00-404e-11eb-8649-57f70a830564.png)

![image](https://user-images.githubusercontent.com/50364579/102433657-9cf71f80-404e-11eb-9aa0-d23cf595c7db.png)

### Reference link

Here's a link to a wiki on how to create a Benchmark via Editor

[codalab/competitions-v2](https://github.com/codalab/competitions-v2/wiki/Competition-Creation:-Form)

## Create dataset type benchmark

# Create Benchmark by Bundle

Creating benchmark through bundles is a much more efficient way than editors.

I will show you 2 different levels of difficulty in the bundle to create the benchmark.

## Create algorithm type benchmark

### Simple Version Example: CLASSIFY WHEAT SEEDS

### Step 1: Download bundle via Github link

[codalab/competitions-v2](https://github.com/codalab/competitions-v2/tree/develop/src/tests/functional/test_files)

Click on the link above to download the bundle in the screenshot.

![image](https://user-images.githubusercontent.com/50364579/102433828-aa140e80-404e-11eb-9886-3f6960eb6a5e.png)

### Step 2: Go to the benchmark upload page

![image](https://user-images.githubusercontent.com/50364579/102433943-b1d3b300-404e-11eb-9594-39de8566c6a0.png)

![image](https://user-images.githubusercontent.com/50364579/102433960-bbf5b180-404e-11eb-8102-26c03d5084b8.png)

![image](https://user-images.githubusercontent.com/50364579/102433974-c57f1980-404e-11eb-9b50-54b170755850.png)

### Step 3: Upload bundle

After the bundle has been uploaded, you will see the screenshot shown below.

![image](https://user-images.githubusercontent.com/50364579/102433995-ce6feb00-404e-11eb-95c9-2ed9e5d8bb54.png)

### Step 4: View your new benchmark

![image](https://user-images.githubusercontent.com/50364579/102434012-d6c82600-404e-11eb-85dd-88338d7aa033.png)

![image](https://user-images.githubusercontent.com/50364579/102434028-e182bb00-404e-11eb-9de8-002e4589db66.png)

### Advanced Version Example: AutoWSL

The steps are exactly the same as CLASSIFY WHEAT SEEDS, and the following is the download link of the bundle

[codalab/competitions-v2](https://github.com/codalab/competitions-v2/tree/codabench/sample_bundle/src/tests/functional/test_files/AutoWSL_sample/code_submission)

The term "advanced" in this context means that the internal structure of the competition bundle will be more complex than `CLASSIFY WHEAT SEEDS`.

### Reference link

Here's a link to a wiki on how to create a benchmark via Bundle upload

[codalab/competitions-v2](https://github.com/codalab/competitions-v2/wiki/Competition-Creation:-Bundle)

## Create dataset type benchmark

### Example: AutoWSL

[codalab/competitions-v2](https://github.com/codalab/competitions-v2/tree/codabench/sample_bundle/src/tests/functional/test_files/AutoWSL_sample/dataset_submission)

# Benchmark Example

example bundles for code & dataset competition could be found here

[codalab/competitions-v2](https://github.com/codalab/competitions-v2/tree/codabench/sample_bundle/src/tests/functional/test_files/AutoWSL_sample)

## code submission

[Codalab Competitions](https://www.codabench.org/competitions/194/)

## dataset submission

[Codalab Competitions](https://www.codabench.org/competitions/195/#/pages-tab)

# How do I set up submission comments for multiple submissions?

## Steps

### Step 1: click edit button

![image](https://user-images.githubusercontent.com/50364579/102434058-f5c6b800-404e-11eb-98e2-88ee12195d7a.png)


### step 2: enabled multiple submissions on leaderboard

![image](https://user-images.githubusercontent.com/50364579/102434073-fcedc600-404e-11eb-859c-658fdc57bb37.png)

![image](https://user-images.githubusercontent.com/50364579/102434089-04ad6a80-404f-11eb-9f70-faa80fa8b6ba.png)

### step 3: set up submission comment

![image](https://user-images.githubusercontent.com/50364579/102434105-0e36d280-404f-11eb-99b1-dae0127cb941.png)

### step 4: save all changes

![image](https://user-images.githubusercontent.com/50364579/102434120-168f0d80-404f-11eb-91e1-04f52a7dd77a.png)

### step 5: leave a comment before making submission

![image](https://user-images.githubusercontent.com/50364579/102434132-1d1d8500-404f-11eb-8370-11fe623f3d2f.png)

### step 6: check out leaderboard

![image](https://user-images.githubusercontent.com/50364579/102434153-27d81a00-404f-11eb-9aea-86763cc0d631.png)

# Reference

For the five types of datasets mentioned above (input_data, ingestion_program, reference_data, etc.), the corresponding explanations can be found in the github wiki.

For more features of the Codabench platform, please refer to the wiki.

[codalab/competitions-v2](https://github.com/codalab/competitions-v2/wiki)
