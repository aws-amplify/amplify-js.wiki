# Amplify JavaScript Focus Areas 2023

The Amplify JavaScript library is an open source project that makes it simple to connect your frontend web or React Native app to AWS services. We’re sharing these focus areas to provide visibility into our work and the direction we are taking for the rest of 2023. Your feedback is essential to how we prioritize our work, and we may re-prioritize these focus areas based on what is critical to you.

If you have feedback about what we should work on next, you can contact us by either [filing an issue](https://github.com/aws-amplify/amplify-js/issues/new/choose) in our GitHub repository, or using the "thumbs-up" emoji reaction on an issue's first comment. We invite contributions both towards the following themes and in any other areas that are important to you. For more information about becoming a contributor, check out the [AWS Amplify Contributor Program](https://docs.amplify.aws/contribute/).

## Making Fullstack App Development Easier for You

For the past 5 years, we've been working to simplify fullstack app development. We know connecting an app to the cloud can be time-consuming and complex. Our mission is to make app development as fast and seamless as possible for you. That's why we built Amplify to handle the building of features like authentication, data storage, and content delivery. 

In 2023, we've continued improving Amplify based on your feedback. We launched new [push notification capabilities](https://aws.amazon.com/about-aws/whats-new/2023/04/aws-amplify-push-notifications-mobile-cross-platform-apps/) for React Native to help you better engage your users. We have also [reduced our bundle sizes](https://aws.amazon.com/blogs/mobile/aws-amplify-javascript-library-announces-leaner-bundles-and-faster-load-times/) for web apps to improve your app performance. Our team has also closed more than 200 GitHub issues covering a combination of feature requests and bug fixes across our Authentication, Storage, and GraphQL API categories.

We want to thank you for your partnership. We'll keep refining the library to further simplify cloud integration and your development experience.

## Focus areas

The following focus areas describe the biggest opportunities and bets we are making in 2023 to help you build your apps. We are working to deliver these features and enhancements to you as soon as we can.

### TypeScript first experience

We're working on seamlessly supporting TypeScript with our Amplify JavaScript library. This is in response to your [requests](https://github.com/aws-amplify/amplify-js/labels/TypeScript) to improve our TypeScript coverage and definitions. By providing TypeScript types to all our APIs, building complex and scalable apps becomes more efficient and less error-prone. You will also benefit from auto-completion, and inline documentation right inside your IDE, which will supercharge your productivity.

Using TypeScript will also reduce runtime errors, and ultimately support you in delivering higher quality products to your customers. As part of our ongoing support for your development needs, we're also adding TypeScript code snippets to all of our documentation pages to help guide you when building features with AWS Amplify.

We welcome your feedback on our revised TypeScript types on this [RFC](https://github.com/aws-amplify/amplify-js/issues/11113). 

### Optimizing performance and end-user experience

As developers, you strive for your apps to scale seamlessly, and match your evolving needs and broadening use cases. To support this [heavily requested](https://github.com/aws-amplify/amplify-js/labels/bundle-size) enhancement, we are focusing on significantly reducing the bundle size of the Amplify JavaScript library. 

By enhancing our tree-shaking capabilities, we are refining our library to improve your app’s performance, enabling you to deliver a smooth, fast, and reliable experience for your users. In our initial testing, our prototypes have shown drastic reductions in bundle size as high as 60%. For your customers, this will translate into a more performant and delightful user experience.

### Elevating Amplify Auth: Next-level Security and Enhanced User Experience

In response to your [needs](https://github.com/aws-amplify/amplify-js/issues/1896) for robust security and seamless user experience, we're working on enhancements to the Amplify Auth category. Our overarching goal is to augment the security of apps built with Amplify while simplifying your end users' registration and login experience. We are working on enabling MagicLink and one-time passwords to work with minimal code and setup. These login options provide your customers with a convenient way to register and login to your apps without needing to remember a password, while also creating a higher security posture by eliminating password leaks. We're also exploring support for WebAuthN login mechanisms, such as Google and Apple Passkeys, or hardware keys. These modern Two-Factor Authentication mechanisms provide your customers with a secure and seamless mechanism to verify their identity.

We are also working on enabling you to integrate with your identity provider of choice and use it seamlessly with the rest of the Amplify categories, such as API or Storage.

### Enabling Seamless Integration with MySQL and Postgres Databases

We have heard feedback from you that you need a way to seamlessly integration your existing MySQL or Postgres databases with your frontend applications. Therefore, we're enhancing the functionality of our GraphQL API category to accomplish this with minimal setup. This enhancements will enable you to use your existing relational databases and the data they contain, while leveraging our robust authorization rules to manage data access, to create customizable and personalized user experiences. 

We welcome your feedback on this [RFC.](https://github.com/aws-amplify/amplify-category-api/issues/815)

### Unleashing Speed and Security in Content Delivery with Amplify Storage

We understand the significance of delivering content swiftly and securely for your users. We're working on enriching the functionality of Amplify Storage to further enhance that experience. Our goal is to enable you to serve content globally, at lightning speed, while also offering granular access control to craft personalized user experiences. We frequently receive [requests](https://github.com/aws-amplify/amplify-js/issues/9418) from you to enable serving content through public static URLs and employing an edge caching mechanism using a CDN for faster global delivery. Amplify will provide you with a mechanism to invalidate your cache whenever new files are uploaded using the Amplify Storage category.

### Expanding Web Framework and Tooling Flexibility

The complexity and diversity in modern web application development is vast, with many rendering methods and frameworks to choose from. Each offers unique advantages with tradeoffs that impact performance, SEO, and user experience. Recognizing [your need](https://github.com/aws-amplify/amplify-js/labels/SSR) for flexible tools that adapt to this dynamic environment, we are enhancing Amplify's server-side rendering (SSR) support. This includes integration with middleware for Next.js apps, SSR support for the Storage and Analytics categories, improved support for Next.js App Router, and extending SSR compatibility for frameworks such as Nuxt.js, SolidJS, and Astro.

Developers building with Vite will get a hassle-free start with no additional configurations needed for new projects. These improvements reinforce our commitment to providing versatile support that meet your evolving web development needs, while still enabling you to use the tools and frameworks you prefer.

### Unlocking Observability and Monitoring

Frontend observability is a crucial component in modern web development. It provides real-time insights into an application’s behavior, performance, and potential errors under real-world conditions. Observability also empowers you to identify bottlenecks and issues that might not be visible during the development or testing stages.

We are planning on adding a feature for adding logging and observability to the Amplify library logs in your deployed web and React Native apps, powered by Amazon CloudWatch. You will be able to write custom logs, at different logging levels, to help you detect issues and raise alarms when needed. You will be able to control your logging configuration remotely, to change logging levels, and to specify receiving logs from specific users if needed. With these observability features, you can adopt a proactive, data-driven approach to optimizing your applications and granularly detecting issues for your users, leading to smoother, faster, and more reliable user experience.

## Looking Ahead

We are dedicated to helping you create captivating apps that scale with your business and delight your users. We are also committed to involving our community as we move forward. Your feedback is a key ingredient in the features we build, and you can reach our team on our [Github](https://github.com/aws-amplify/amplify-js/issues) repository or our [Discord](https://discord.gg/amplify) server. Stay tuned for more updates as we deliver on these feature this year!