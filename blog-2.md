How do Generics allow you to build reusable components and functions that stay strictly typed regardless of the data structures passed in?


TypeScript-এ Generics কেন গুরুত্বপূর্ণ

Introduction

Generics হলো TypeScript-এর খুবই powerful একটি feature। এটি reusable এবং type-safe code লিখতে সাহায্য করে।

একই logic বারবার না লিখে Generics ব্যবহার করে একবারেই multiple type handle করা যায়।



Generics কী?

Generics মূলত placeholder type ব্যবহার করে কাজ করে। সাধারণত `<T>` দিয়ে এটি লেখা হয়।

code: 
function identity<T>(value: T): T {
  return value;
}

এখানে T হলো একটি placeholder type।

Generics ব্যবহার
একই function এখন বিভিন্ন ধরনের data নিয়ে কাজ করতে পারে।

identity<string>("Hello");
identity<number>(100);

এখানে একই function string এবং number দুই ধরনের value handle করছে।

Generics না থাকলে কী হতো?
Generics না থাকলে আলাদা আলাদা function লিখতে হতো।
function getString(value: string): string {
      return value;
}
function getNumber(value: number): number {
      return value;
}

এতে code duplication বেড়ে যায়।
Generics ব্যবহারের সুবিধা


1. Reusable Code
একটি function বিভিন্ন ধরনের data নিয়ে কাজ করতে পারে।
function getFirstElement<T>(items: T[]): T {
      return items[0];
}
এটি string, number কিংবা object — সবকিছুর জন্য কাজ করবে।

2. Strong Type Safety
TypeScript automatically সঠিক type বুঝতে পারে।
const firstNumber = getFirstElement<number>([1, 2, 3]);
এখানে firstNumber একটি number হিসেবে detect হবে।

3. Cleaner Code
কম code লিখেই বেশি কাজ করা যায় এবং project maintain করা সহজ হয়।
Interface-এর সাথে Generics
Generics interface-এর সাথেও ব্যবহার করা যায়।
interface ApiResponse<T> {
      success: boolean;
  data: T;
}


Example:
const response: ApiResponse<string> = {
      success: true,
  data: "Data loaded successfully",
};
এতে interface আরও flexible হয়।


Conclusion
Generics TypeScript development-এ খুবই গুরুত্বপূর্ণ। এটি reusable, scalable এবং maintainable code লিখতে সাহায্য করে।
বড় project-এ clean এবং type-safe code লেখার জন্য Generics ব্যবহার করা অনেক দরকারি।