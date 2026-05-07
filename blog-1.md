Why is any labeled a "type safety hole," and why is unknown the safer choice for handling unpredictable data? Explain the concept of type narrowing.

TypeScript এ any এর বদলে unknown কেন বেশি Safe


Introduction

TypeScript ব্যবহার করার মূল কারণ হলো code কে আরও safe এবং error free করা। JavaScript এ অনেক সময় type related problem হয়, আর TypeScript সেই সমস্যা কমাতে সাহায্য করে।

TypeScript এ any এবং unknown নামে দুইটি type আছে যেগুলো যেকোনো ধরনের value store করতে পারে। কিন্তু এই দুইটার মধ্যে অনেক বড় পার্থক্য আছে।


any কী?

any ব্যবহার করলে TypeScript মূলত type checking বন্ধ করে দেয়।


let data: any = "Hello";

data.toUpperCase();
data.randomMethod();

 
এখানে TypeScript কোনো error দেখাবে না, যদিও randomMethod() আসলে exist করে না। 
এ কারণেই any কে অনেক সময় type safety hole বলা হয়। কারণ এটি TypeScript এর safety system bypass করে দেয়। 

any ব্যবহার করলে সমস্যা কী? 
any ব্যবহার করলে compile time এ error ধরা না পড়ে runtime এ problem দেখা দিতে পারে। 

let value: any = 100; 
value.toUpperCase(); 
এই code run করলে error আসবে, কারণ number এর মধ্যে toUpperCase() method নেই। 
বড় project এ বেশি any ব্যবহার করলে debugging কঠিন হয়ে যায়। 



unknown কী? 
unknown হলো any এর safer version। 
এখানে যেকোনো value রাখা যায়, কিন্তু ব্যবহার করার আগে type check করতে হয়। 
let userInput: unknown = "TypeScript"; 


এখন যদি সরাসরি method ব্যবহার করতে চাই: 
userInput.toUpperCase(); 
তাহলে TypeScript error দেখাবে। 


Type Narrowing 
unknown ব্যবহার করার সময় আগে type verify করতে হয়। এই process কে বলা হয় type narrowing। 


let userInput: unknown = "TypeScript"; 
if (typeof userInput === "string") { 
  console.log(userInput.toUpperCase()); 
} 


এখানে typeof ব্যবহার করে নিশ্চিত করা হয়েছে যে value টি string। 
কেন unknown ভালো? 


1. বেশি নিরাপদ 
ভুল method ব্যবহার করা থেকে বাধা দেয়। 
2. Runtime Error কম হয় 
Type check করার কারণে unexpected error কম হয়। 
3. Code Maintain করা সহজ 


Code future এ update বা debug করা সহজ হয়। 
Conclusion 
any flexibility দিলেও এটি TypeScript এর type safety নষ্ট করে দেয়। অন্যদিকে unknown একই flexibility বজায় রেখে code 
কে safe রাখে। 
তাই real world project এ সম্ভব হলে any এর বদলে unknown ব্যবহার করাই ভালো।