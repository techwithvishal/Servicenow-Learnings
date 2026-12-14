&#x20;                                                               **Developer things :**



**Vakratunda Mahakaya Suryakoti Samaprabha.**

**Nirvighnam Kuru Me Deva Sarvakaryeshu Sarvada**



**--> alt+f and then use s for google lens search**

**--> Testing k time apni development ki saare edge cases cover kia kro har loop whole tabhi achi testing hogi and agr testing achi hogi , apko apne aap hi feedback points milenge then use fix kroge to apki development bhi achi hogi**

**Always use condition filter in BR --If you are not using or using in code then br trigger all the time -----S Bharath**



**The full form of RSVP is the French phrase répondez s'il vous plaît, which means "please respond" or "please reply."**



**Never take the xml for multiple records like updatesets , role, group from list view**

**we have to export xml for each updateset, each role, each group etc like aapko ek ek chiz ki andar jakr xml export krni hoti h
agar aap bhar s list view s loge to it only list view ki xml hogi vo andar kuch ni hoga usme**



**LWD = Last Working Day**



**Learnings of Servicenow :**



1. Schedule job --- versions are not captured for schedule job also update set m bhi schedule job capture nahi hota h we need to export xml of schedule job like uat and prod p xml move krna hoga



2\) inactive checkbox click means field ko inactive true kar dia



3\) What is Kb Article in servicenow and why and how we used for which purpose and use case

4\) how to use system property and why and what is the syntax and use case



5\) What is Knowledge management, what is knowledge article how can we create and when ?



Ans -- basically knowledge article guide the end user

basically like agar hume ya end user ko koi problem aari h like vo outlook ni access kar para mobile m to he can go and read the article in which instruction and guide are there for him



iske liye we need roles like knowledge, knowledge\_manager, knowledge\_admin



6\) before in active or delete something like field ye jarur check kr lena ki vo field kisi s inherit to ni hori
agr aap use active false kr doge to vo





7\) bg m ya code m aagr apko koi kuch change krna h pure code m like var name sitework se worksite to
sitework p double click then press ctrl + f2 kro and naya var name likho vo har jagah update ho jayega------ lf bharat



\-------------------------------------------------------------------------------------------------------------------------------------------------

&#x20;                                               **Lerarning of this week (5/10/26-10/10/26)**

8\) What is interceptor in servicenow?

ans) An Interceptor in ServiceNow is a component that intercepts a user's request/action and decides what should happen before the request continues.



basically **change module** m it is used

**sys\_wizard =** **is the backend name of interceptor table**



9\) What is the Correlation ID field in a ServiceNow Incident?



The Correlation ID is basically an **external/reference ID used to connect an Incident with another system or application.**



10. how we can use map in code like i have used in br today so go through the syntax and practice 1-2 code also know when it use?



11\) **how can we use like this line**



var project = current.parent.getRefRecord();

&#x20;   if (!project.isValidRecord())

&#x20;       return;



&#x20;   // Update only if the value is actually different

&#x20;   if (project.getValue('project\_status') != 'otp') {

&#x20;       project.setValue('project\_status', 'otp');





&#x20;       project.update();

&#x20;   }



basically it is very common always remember ki jab bhi apko parent record par kuch set karan koi field m koi bhi value child table k behalf par to aap always ek aasa after br likhenge jisme aap getref use karenge



var project = current.parent.getRefRecord();

if(!project.isVakidRecord())

return;



if(project.getValue('Parenttablefieldname') != 'which value you want to set'){
project.setValue('Parentfieldname', 'valuewhichyouwanttoset');

}







12\) **Sys\_trigger** = in this table we can see the schedule job ki schedule job trigger hui h ya nhi



**13) /xml =** by using this on any table form you can open the xml of this form

\--------------------------------------------------------

14\) **What is JSON.parse()?**



JSON.parse() is a JavaScript method that converts a **JSON-formatted string into a JavaScript object** so you can access its individual values.



When do we use it?

When an external API sends data in JSON format and we need to extract specific values from the response.



2\. Example



Suppose an external API sends this JSON response:



{

&#x20;   "name": "Vishal",

&#x20;   "department": "IT"

}



We want to extract the employee's name.



var responseBody = '{"name":"Vishal","department":"IT"}';



var parsedData = JSON.parse(responseBody);



var name = parsedData.name;



gs.info(name);



Output:



Vishal



3\. How does it work?

responseBody → Stores the JSON response as a string.

JSON.parse(responseBody) → Converts the JSON string into a JavaScript object.



parsedData.name → Extracts the employee's name.



gs.info(name) → Prints the name in system logs.



4\. Real-world ServiceNow example

var response = r.execute();

var responseBody = response.getBody();



var parsedData = JSON.parse(responseBody);



gs.info(parsedData.status);



Here, ServiceNow executes a REST request, receives a JSON response, and extracts its status value.



Remember:



**JSON.parse() → String to JavaScript object.**

**JSON.stringify() → JavaScript object to JSON string**



\---------------------------------------------------------------------------------------------------------------



**15)In ServiceNow, "Use mutual authentication" is like a double-sided security check between two computer systems.**

**Here is how it works in layman's terms:**



**The Regular Way (Standard Security)**



Imagine you go to a high-security building. You look at the building, see the official sign, and think, "Yes, this is the correct place." You trust the building. Then, you show your ID card at the door so the building trusts you.

In a standard REST message, your **ServiceNow system checks the other website's digital certificate to make sure it's not a fake website.** Then, ServiceNow sends a username and password to log in.



**The Mutual Authentication Way (Double Security)**



With Mutual Authentication (also called **two-way SSL or TLS**), both sides must prove exactly who they are using official digital badges (certificates) before any data is shared.

1\. ServiceNow checks the external system: "Prove to me you are the real server." (The server shows its certificate).

2\. The external system checks ServiceNow: "Prove to you are the real ServiceNow system authorized to talk to me." (ServiceNow shows its certificate).



\---------------------------------------------------------------------



**16) You can use this filter condition in list view**
like aapko dekhne h ki January 1 se 30 June k bich kitne incident raise hue h to filter condition m hum ye condition laga sakte h



**create at after 1 -jan -2026**

&#x20;   **AND**

**create at before 30 jun 2026**



so basically aap filter condition s hi ye kaam kar sakte ho



\----------------------------------------------------------------------------------------------------------------

**This Week Learning (21-10-2026)**



1. **Why we use use or prefer to use utils in naming convention of script include like Incidentutils**

**Utils stands for Utilities** — a collection of reusable helper functions that perform common tasks, such as data formatting, validation, or calculations.



In ServiceNow, a Script Include named **IncidentUtils** typically contains reusable methods related to incidents that other scripts can call whenever needed.



2\) **incident awaiting caller p close ho jata h 3 days baad if agar usko koi reply nahi aaya to**



**3) types of data we have in servicenow:**



a)foundation data

b)transactional data

c)



**2) Paper Clip icon =** vo icon like attachment icon jo hota h form p that icon is called **paperclick icon**

**3) why we create data source in servicenow under system import set?**





**---------------------------------------------------------------------------------------------------------------**

&#x20;                                              **This week learning(EV Enhancement)**



1. &#x20;          **on the click of ui action (download excel template) we need to download the excel file**

&#x20;

\--> iske liye aapko sabse phle ek **system property bnao** and us system property m **paper icon p click kro** and vo template ya pdf attach krdo jo aapko ui action k click krne par download krni h now save the form without filling value field in system property



\--> aab **sys\_attachment.list** pr jao aapki attach ki hui pdf ya file waaha show hogi uski **sys id uthao and system prop k value m uski sys id daal do**



now uss system property ko define kra do like script include vgera m and then us ui action p aakr us function/system property ko call krdo -----bs simple done



script include m ek function banado and usme return krdo system property ko like



**getTemplateid: function(){
return gs.getProperty('system property name', '');**

**}**



and then aab aap apne us ui action par jao jo aapne banaya tha download excel template wala usme usko client side banake on click field m koi bhi function banalo like **downloadTemplate()**



now ui action m script m likho ki like phle glideajax object bnao and apna function call karao script include wala



function downloadTemplate() {
var ga = new GlideAjax('script include api name');

ga.addParam('sysparam\_name' , getTemplateid');

ga.getXMLAnswer(function(answer) {
if(!answer){
alert('Template not found. Please contact the administrator.');

&#x20;           return;

}

**g\_navigation.open('/sys\_attachment.do?sys\_id=' + answer, '\_self');    // this line is v imp bcz yahi download kregi**



**});**

**}**





**Ques)2 Sys\_param query s kaise khelna hai like url m jo bharat bhai n dala tha like ki filter condition ki state ko change na kar paye
first need to understand sys\_param kya h url m kya chiz kiske liye hoti h**



**Ans)** in unified navigation menu m
link type m daalo url



and url ka **Syntax will be this:**

**your\_table\_list.do?sysparm\_fixed\_query**



isse kya hoga apka fixed query hoga like filter ko change ni kar payega koi



**Quse 3) What is GlideTableHierarchy ?**



Ques**4) what is encoded query and like add encoded query in servicenow**



**Note = Important: %26 represents the \& character in a URL.**



1. **incident close complete hone k baad active false ho jata h**





**use tab key for next row or field in servicenow--- smart trick**



**Note = string field we cannot group by in report and dashboard in servicenow**



**------------------------------------------------------------------------------------**

&#x20;**This week learning:**



1. **sysevent\_register =** backend table name of **event registry** like we need to fire when we fired event so first we need to create event



2\) **in email logs** so we have columns in list view
**imp thing is --- recieptnent (to waale member show krta h) cc wale krta h copied field m  Copied(cc)**





**\*\*3)\***\*In the Email Notification Message HTML field, you can call an Email Script using this syntax:



**${mail\_script:Your\_Email\_Script\_Name}**





aap apni email script aase call kara sakte ho email notification se and this is the syntax

${mail\_script:your\_email\_Script\_name}





jo hum event banate h uska business logic we can write in script include vgera m but uss event ko listen kon krta h

event ko listen krte h hum through email notification like when to send condition m even fired daalne par













































































**---------------------------------------------------------------------------------------------------------------------------------------------------------**

&#x20;                                                             **This Week Learning(9-11-2026)**

&#x20;**Ques 1) System Property syntax of using in script include**

&#x20;**Ans  gs.getProperty('system property name' , 'default value')**



**Ques2) What is this.getparameter**

**Ans**  var tbl = this.getParameter('sysparm\_target\_table'); is used server-side inside a Client-Callable Script Include to retrieve a parameter passed from a client-side script via GlideAjax





**Ques 3) What is addNotNullQuery() in ServiceNow?**

**Ans-->** addNotNullQuery() is a GlideRecord method used to fetch records where a particular field is not empty (contains a value).

When do we use it?

\- When we want to ignore records with empty fields.

\- When we only need records containing some value in a particular field.



**Syntax**

**gr.addNotNullQuery('field\_name');**



Example

Suppose you want to fetch EV Station records where Project ID is populated.



**var gr = new GlideRecord('sn\_cmdb\_ci\_class\_ev\_station');**

**gr.addNotNullQuery('u\_project\_id');**

**gr.query();**



**while (gr.next()) {**

&#x20;   **gs.info('Project ID: ' + gr.getValue('u\_project\_id'));**

**}**





**Ques 4) What are connectors in servicenow and how can we use the connectors ?**

**Ans** a prebuilt integration component that defines how to communicate with external applications, databases, or systems without needing complex custom code



\-----------------------------------------------------------------------------------------------------------------------------------------------------------

&#x20;                          **Ques 5) what is workspace in servicenow how can we create workspace and when we use workspace ?**

&#x20;  A Workspace is a dedicated user interface where users can manage their work, records, tasks and activities from one place.

workspace basically we create with the help of ui builder (under now experience framework)



hum apna khud ka custom workspace bana sakte h basically hum ui builder s new workspace ya portal bana sakte h



In simple words, instead of navigating through multiple modules, lists and forms, users get a single organized screen to perform their daily work.

**Example:**

&#x20;**1)ITSM → Service Operations Workspace**

&#x20;**2)CMDB Workspace**

&#x20;**3)Customer Service → CSM Configurable Workspace**

&#x20;**4) HR → HR Agent Workspace**



* **How can we create workspace ??**

**Ans** basically we have **2 methods** to create workspace



1)using **UI Builder**

2)using **App engine studio**



**lets learn from yt playlist**



what is appshell ui in ui builder form when we click create new (next experience) => nothing it is like the type of experience that we are going to build like

workspace app shell

breadcumb app shell

header app shell

portal app shell



workspace bnane k baad usme then uske liye hume **ek page bnana pdta** h like

phle humne workspace banaya then uske andar page

similarly jaise hum portal m bnate h like phle portal then page



ok so you can select any template page or you can create from scratch your own page

so after adding the page now you can add the components from left side se jaaha page show krra





\------------------------------------------------------------------------------------------------------------------------------------------------------------

&#x20;                                                       **This week learning (27/11/2002)**



1. **system property ko admin directly use kr skta h fetch krkr but intiator user nahi kar skta directly i think**

**thats why maine kya kia tha uss excel template ko kisi aasi jagah attach kia jaaha directly us chiz ko end user use kr skta h like table form
maine ek variable bnaya usme attachment attach ki --> sys\_attachment m s us upload attachment ki sys id uthake system property m daal di**



**2) What is virtual agent in servicenow ?**

**Ans-->** ServiceNow Virtual Agent is a conversational chatbot platform that allows users to interact with ServiceNow through a messaging interface.



It uses Topics, Natural Language Understanding (NLU), and automated workflows to understand user requests and perform actions.

Suppose an employee wants to raise an incident.

1\. Employee opens the Virtual Agent chat.

2\. Types: "I am unable to access my laptop."

3\. Virtual Agent understands the request.

4\. It asks some questions, such as issue description and priority.

5\. It creates an incident record in the ServiceNow incident table.

6\. It provides the incident number to the employee.



**Virtual agent ek module hota h filter navigator k andar aap type krna virtual agent to usme designer krkr aayega**



**------------------------------------------------------------------------------------------------------------------------------------------------------------**

&#x20;                                              **This Week Learning (30-11-2026 - 5-12-2026)**



1. **What is list V2 compatible and list V3 Compatible in ui action when ui action is client side ?**

Ans --> A list view is the screen that displays multiple records of a table in rows and columns (for example, the Incident list). The List v2/v3 Compatible checkboxes only decide whether a client-side UI action appears on that screen, such as in the list banner, context menu, or choice dropdown. They have no effect on a single record's form view



**2) Event-Based Notification Approach – Short Notes**

Kab use karte hain?

Jab kisi specific condition ya business event ke basis par email/notification trigger karna ho, especially server-side script se.

Steps:

1\. Event Registration: Sabse pehle event create karte hain aur unique event name register karte hain.

2\. Email Notification: Notification create karte hain, jisme table, event name, recipient, subject aur HTML body configure karte hain.

3\. Business Rule: BR mein business logic likhte hain:

&#x20;  - Required condition check karte hain.

&#x20;  - Record update karte hain.

&#x20;  - Condition satisfy hone par gs.eventQueue() se event fire karte hain.

4\. Event Trigger: Event fire hote hi us event se associated notification trigger hoti hai.

Our Use Case (UTR Received)

SAP → Expense Booking Update → BR Executes → LP Payout Task Update → UTR Check → Event Fire → Vendor Gets Email.

Remember:

\- BR: Kab event fire karna hai?

\- Event: Notification ko trigger karne ka mechanism.

\- Notification: Kisko aur kya email bhejna hai?



Interview Point: Event-based approach tab follow karte hain jab humein server-side business conditions ke basis par notifications trigger karni ho, without coupling email logic directly with the Business Rule.



**3) What is email.setSubject() in ServiceNow, where is it used, and how do you implement it?**

**Ans** email.setSubject() is a server-side method used inside Notification Email Scripts (sys\_script\_email) to dynamically set or override the subject line of an outbound



email.setSubject("Your dynamic subject string");



\-----

**Ques4) What is ZCC (Zero Copy Connector) in Servicenow**

**Ans-->** A Zero Copy Connector is a data ***integration mechanis***m that allows an application or platform to query, read, and act on live data stored in an external system in real time—without duplicating, moving, or permanently storing that data in the local database.





**Ques5) What is the difference bw Cloning and Upgrade in Servicenow ?**



**--------------------------------------------------------------------------------------------------------------------------------------------------------------------------**

&#x20;                                                                 **This week Learning (07-12-2026)**



**Note = This week i have learnt about gliderecord syntax and several method like how to delete rec from bg one and multiple , addquery vgera, bg s record create krna and all**



**Challenge = i was not able to edit or modify the sript(like br) on uat**

**solutuon =** go in user profile there in group we need to add one group called \*\****Conditional Script Writer*** (\*\*ye group hume add krna hota h user profile m iske andr shyd koi role hota h jiski wajah s hum modify s kr sakte h script vgera)



**1)AND operator = ^**

**2)OR operator = ^OR**



**-----------------------------**

**3)OOB** jo fields hoti h hamare paas which *is created , created by , updated , updated by* inke backend names hote h ye :

created    =    sys\_created\_on

created by =    sys\_created\_by

updated    =    sys\_updated\_on

updated by =    sys\_updated\_by



\------------------------------

**4) About Event in servicenow**



**Syntax :**

**gs.eventQueue('event\_name', current, parm1, parm2);**



Parameter	Meaning

event\_name	Name of the registered event

current	        GlideRecord object associated with the event

parm1	        First custom parameter

parm2	        Second custom parameter





ServiceNow Event – Step-by-Step Process:



1\. **Event Register karna**

&#x20;  - System Policy → Events → Registry

&#x20;  - New event create karo.

&#x20;  - Event name aur related table select karo.



2\. **Event Fire karna**

&#x20;  - Business Rule ya Script Include mein gs.eventQueue() use karo.

&#x20;  - Jab required condition satisfy ho, tab event fire karo.

&#x20;   **gs.eventQueue('event\_name', current, parm1, parm2);**



3\. **Parameters Pass karna**

&#x20;  - parm1 mein first value pass karo.

&#x20;  - parm2 mein second value pass karo.

&#x20;  - Example: Record Number, Vendor Email.

&#x20;

&#x20;   gs.eventQueue(

&#x20;   'x\_adga\_project\_a\_0.lp\_payout.approved',

&#x20;   current,

&#x20;   current.getValue('number'),

&#x20;   current.getValue('vendor\_email')

);

&#x20;

4\. **Notification Create karna**

&#x20;  - System Notification → Email → Notifications

&#x20;  - When to send mein Event is fired select karo.

&#x20;  - Apna registered event select karo.



5\. **Parameters Access karna**

&#x20;  - Email Notification mein **${event.parm1} aur ${event.parm2}** use karo.html box m

&#x20;  - Script Action mein event.parm1 aur event.parm2 use karo.



6\. Testing

&#x20;  - Event fire karo.

&#x20;  - System Policy → Events → Event Log mein check karo.

&#x20;  - Verify karo event aur parameters properly pass hue hain ya nahi.

Short flow yaad rakho:



Register Event → Fire Event → Pass Parameters → Notification/Script Action → Access Parameters → Test

\------------------------------



**5)                                      Email Script (Mail Script) in ServiceNow**

**1**. **What is an Email Script?**

An Email Script is a *reusable server-side JavaScript script used to dynamically generate or customize the content of an email notification.*

***jab bhi aapko email notification m dynamically kuch show krna ho like koi link dena ho ya records k count show krne ho jo har baar har notification m alag dynamic ho skte h to is case m email script likhna best h***



***It is written in the Email Scripts module and isko call krate h inside the html of notification m:***



**Syntax:**

**${mail\_script:script\_name}**



2\. Why and when do we use it?

Use case	                            Example

Dynamic email content	             Display record count

Display multiple records	    Show pending LP Payout tasks

Generate dynamic links	           “View the records” link

Conditional content	           Show different messages based on state

Dynamic recipients/CC	           Add CC emails based on logic

Custom formatting	           Create HTML tables in emails





**Avoid an Email Script when:**

\- Email content is simple and static.

\- Standard notification variables are sufficient.

\- You only need to display a few basic field values.



**Remember**

**Notification = When to send and whom to send.**

**Email Script = How to dynamically generate the email content.**



For your LP Payout digest, using an Email Script is a suitable approach because you are generating a dynamic summary of multiple records.



**Note = Practice the atleast 2 email script use case in your pdi**



**------------------------------------**

**6) item\_option\_new = backend table name of variable**

**7) apke servicenow m magnifying glass p click krne s popup error aata h ----- to fix this basically ye apke browser ki problem h not servicenow issue**

&#x20;**browser setting m jana h then priavacy and security m**

**then search pop up and redirect**

**then**

**allowed popup section m jao add click and write this**

**\[ \*.]service-now.com**





\*\***8)Use case** = Auto number field chaiye ek apni custom table p like har baar ek unique number mile like INC00012

Ans --->\*\* For that go to **number definition module** under system definition and there first check for your table it exisit or not you can also change in digit or prefix if it exisit
and if not exist you can go and click on new button



\-----------------------------------

**9) encodeURIComponent(query) → Converts special characters into URL-safe format.**







**----------------------------------------------------------------------------------------------------------------------------------------------------------**

&#x20;                                                            **This Week Learning (14-12-2026)**



1. **sys\_group\_has\_role = is table m hum check kar sakte h ki particular group k paas kya role h** 
2. **sys\_user\_has\_role = is table m hum check kar skate h ki particular user k paas kya Konsa role h** 
3. **sys\_app = is table m hamari saari custom app/application store hoti h** 

&#x20;            **yahi s hum apni koi bhi application open krke usko publish to updateset krkr publish krkr uska xml lekar apne pdi m daal sakte h** 



**4) sys\_audit\_delete (Deleted Records) under system definition isme jaakr hum apne deleted records dekh sakte h unka backup le sakte h** 



