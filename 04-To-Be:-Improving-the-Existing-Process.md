<p align=justify> Digitalization of Hazlenut’s initial procurement process took place in two broad steps. In a first stage, the human tasks were digitalized. However, the group soon realized that simply digitalizing human tasks was not enough to fully leverage the potential of advancements inherent in the as-is process. In a second step, therefore, the overarching process was looked at from the angle of general improvements such as erasing redundant steps as well as further efficiency and effectiveness gains to be realized through smart automation.<\p>

## Step 1: Digitalizing all Human Tasks
<p align=justify> The group’s initial idea was simply to digitalize the existing process: instead of filling out the physical Laufblatt, users were directed to a form in Camunda requesting the necessary data for the initial procurement process. <\p>

![Figure 3: Digitalizing the As-Is Process (Step 1)](https://github.com/DigiBP/DigiBP_Kalari/blob/master/Wiki/Images/To-Be-V1Part1.PNG)
![Figure 3: Digitalizing the As-Is Process (Step 1)](https://github.com/DigiBP/DigiBP_Kalari/blob/master/Wiki/Images/To-Be-v2Part2.PNG)
Figure 3: Digitalizing the As-Is Process (Step 1)

<p align=justify> As depicted in Figure 3, however, the general process conduct, the parties involved and the steps taken, were left untouched, turning the group’s first achievement into the creation of a digital checklist based on the original process. The improvements brought to the process in this first digitalization of the data entry were twofold. Firstly, all of the initial process’ shortcomings associated with its physical basis in the form of the Laufblatt such as the risk of data loss or illegibility were mitigated. Secondly, this first step built the grounds for digitalized workflow automation. Instead of triggering the following task by sending the physical Laufblatt, the preceding unit receives a digital task in Camunda. Some first but still very simplistic aspects of standardization, digitalization as well as automation were introduced to the as-is process. <\p>

## Step 2: Creating the To-Be Process through Automation

### Process Walk Through Video on Youtube
In order to give the reader a clear overview on how the automated process is working we created a video:

[![Process Walk Through](http://img.youtube.com/vi/KHl9jh_oFlo/0.jpg)](http://www.youtube.com/watch?v=KHl9jh_oFlo "Process Walk Through")

#### Figure 4: Automated To-Be Process
![Figure 4: Automated To-Be Process](https://github.com/DigiBP/DigiBP_Kalari/blob/master/Wiki/Images/Automated%20To-Be%20Process.png)

### Introducing a Chatbot to the Data Collection
<p align=justify>As a very first additional improvement, the formerly manually filling out of the Camunda form was taken over by a newly implemented chatbot.
The introduction of a chatbot to the process implies various improvements: firstly, the chatbot is trained to process commonly used expressions. This allows for a standardization of user entries allowing for a later automatic re-use and recognition of the terms entered. The chatbot furthermore ensures the completeness of user entries: all necessary fields have been flagged as “mandatory”, leaving the chatbot asking for further information until he has received the necessary inputs. An additional advantage is found in the chatbot asking whether it is a completely new or an already existing product in the beginning. In the former process versions, human intervention was needed in case of an already existing offer being brought to the initial procurement process. If the user says “no” to the question whether it is a completely new offering, the process is automatically terminated by the chatbot directing the user to a discussion with their supervisor.
A gain in efficiency is experienced in the chatbot’s structured and automated data collection: everything the user enters is filled into a Google spreadsheet, automatically propagating the afore-mentioned Camunda form via Integromat. </p>

### Amend Additional Dispatch Data
<p align=justify> The chatbot’s questions are answered by members of Hazlenut’s R&D department. The task amend additional dispatch data considers the fact that procurement managers might have deeper technical knowledge and additional information on the components to be procured such as sizes, materials etc. Currently, this human task is a non-mandatory placeholder to be specified in case of the automated process being brought to use in reality. </p>

### Automated Request for Quotation
<p align=justify> This process task automates and unites various human tasks and decisions of the previous process versions. Firstly, a decision table selects all suppliers offering the component under consideration. An additional logic makes sure that only suppliers with reasonable price and quality are included. These suppliers are then automatically sent an individualized E-Mail with a quotation request. With the E-Mail, suppliers receive a link, granting them access to the quotation tool. This tool standardizes and unifies the data entered by suppliers. It furthermore ensures the centralized availability of suppliers’ responses instead of these ending up in one employees E-Mail box only. Maybe the most obvious advancement the automated request for quotation introduces to the initial procurement process is the massive reduction of manual human interaction as well as the standardization: the decision table leaves the manual task of researching for suppliers as well as the manual drafting and sending of quotation requests obsolete. With the automatically generated and sent E-Mails, Hazlenut’s data entry is furthermore drastically standardized.</p>

[-->Link to Supply chain management spreadsheet](https://docs.google.com/spreadsheets/d/1pd8zvNf_-brelw99ZKMMiRtkRWzmslpjpZ1VNxuE6gc/edit?usp=sharing)

### Schedule Production
<p align=justify> The new launch’s available data collected by the chatbot, the name of the product, its specification, planned launch date and additional specifications are prompted to the user. As, however, the necessary additional components for production as well as the production time, also depending on the production department’s current capacity are highly individual per offer, a user manually adds these requirements to the available data. </p>

### Post Data to Production Preparation 
<p align=justify> The above-mentioned data is then automatically sent to the production department’s calendar in order to allow for an efficient and effective time-planning as well as to enable intervention in case of a foreseeable overload in the production department’s capacities. As the interface between task and the company under observation has to be built depending on the factually used system, the Excel sheet in the prototype symbolically represents the production department’s calendar. In the current process type, production times are set to one week before the launch date as a default. For real use, a more fine-grained distinction between different products, their complexity and the like could ensure the process’ viability.</p>

### Create Article in SAP and Post Basic Data to SAP
<p align=justify> Generally, the task create article in SAP replaces the formerly manual entering of the data on the Laufblatt to SAP by an automatic addition of the already available data. Now, the already collected product details only must be complemented by the manual entry of the product’s article number, later serving as its unique identifier.
In addition to reducing the manual effort needed, this brings standardization and unity to Hazlenut’s database as well as ensuring the completeness and unambiguity of the data about the product concerned. From this step forward all relevant data is directly amended to the articles master data. Therefore, the SAP is always having UpToDate data.</p>

### Wait for Quotation and Get Data from Quotation
<p align=justify> With this step, further logic is brought to the process. In the automated E-Mail, suppliers are given a week’s time to respond to Hazlenut’s quotation request. The “wait for Quotation” task checks whether this week has already passed or not. If quotation has been requested less than a week ago, the process is not allowed to get any further. Not before the time of a week has passed, the next process step is triggered. This step avoids, on one hand, to rely on the first quotation answer received only. On the other hand, however, unnecessary delays are avoided. In the prototype the timer was set to 7 seconds in order to avoid waiting time in the configuration.</p>

[ --> Link to Quote Request Answer](https://docs.google.com/spreadsheets/d/1mpfHHuP-BzwOUybEZI3U6Vdkbc_6fQE8ixW40bQafxQ/edit?usp=sharing)

### Trigger Procurement and Send Order to Supplier
<p align=justify> Based on the afore-mentioned supplier selection, the user used to get multiple answers on price, quality and expected delivery date. Now, the tool looks for the supplier with the lowest price available and the supplier with the fastest delivery time. The procurement manger can then decide in a human task which supplier fits better for the new product. The order for procurement is then sent automatically to the selected supplier, bringing further standardization, centralization and completeness as well as avoiding manual intervention and re-checks in case of incomplete data entries.</p> 

### Send Order to Production
<p align=justify> In the form of a standardized E-Mail summarizing the necessary details, the production order is automatically sent to the production department, formally kicking-off the production process.

### Automatic price calculation
Based on suppliers’ prices, a product cost sales price is calculated including a surcharge for indirect materials and indirect labour costs, administrative and selling overhead cost allocation and a profit margin.</p>

##### Calculation Scheme
![Figure 4: Calculation Scheme](https://github.com/DigiBP/DigiBP_Kalari/blob/master/Wiki/Images/Calculation%20Scheme.png)

<p align=justify> The final sales-price is therefore automatically calculated. This entails various advantages: firstly, potential calculation errors are avoided. Secondly, the automated price calculation allows for a hard-coded application of business rules such as the profit margin usually added to a product. Human judgement and individual considerations are avoided.</p>

[--> Link to the calculation spreadsheet](https://docs.google.com/spreadsheets/d/1ef4SZMNFTRAfhSFqinLuCDfb5XB11vK4bePSu0L7CFo/edit?usp=sharing)

### Verify Automatic Price Calculation
<p align=justify> Accepting the fact that unknown or codable considerations might have an impact on the automatically calculated price, this task foresees a human verification of the automatically calculated price. </p>


### Additional Improvements
<p align=justify> In addition to the drastically reducing manual human intervention and therefore increasing Hazlenut’s efficiency, step 2 of automating the process has resulted in a decrease of the process’ complexity. Comparing Figure 3 with Figure 4 reveals, for example, that the overall number of human tasks was reduced from 17 to 5. Removing redundancies (such as having two departments amending the dispatch data in the first process versions) as well as leaving aside three departments has resulted in a much leaner and clearer overall process structure. In this argumentation, however, the reader has to take into account that the group has put their focus of the procurement tasks as such, leaving aside the formerly included activities by i.e. the logistics department.</p>

#### Link to the next section:
[05 Technical Documentation](https://github.com/DigiBP/DigiBP_Kalari/wiki/05-Technical-Documentation)