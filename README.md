 My First E-Commerce Dashboard: How I Beat Excel's Glitches
 📌 What This Project Is About
I built an interactive e-commerce sales dashboard to take a messy dataset and turn it into clean, readable business metrics. 

The final dashboard tracks three main things:
* Total Revenue (with proper currency formatting)
* Total Orders
* Average Order Value

I also added interactive filters (slicers) so you can click around and filter the charts by how people paid (Payment Method) or the current state of their delivery (Order Status). The charts break down everything from my top 10 products by revenue to overall delivery performance.



 The Real Story: Fighting Excel's UI Glitches
The final design looks smooth, but getting it to work was an absolute headache. If you've ever tried linking dynamic data directly into Excel shapes, you know exactly how frustrating it can get.

I ran into two major roadblocks that almost halted the project:

1. The Ghost Selection Bug: Every single time I tried to click on my blue KPI cards to link the total revenue, Excel refused to select the actual shape. Instead, it kept clicking right through the shape and selecting random background grid cells like Y31 and T22. Because of this, the formula bar just wouldn't let me link my data.
2. The Formula Error: When I tried standard linking methods, Excel kept throwing a frustrating popup error: "We couldn't find a range reference or a defined name." It felt like the software was completely blind to my calculation sheet.

💡 How I Fixed It
I wasn't going to let a UI glitch ruin the project, so I had to find a workaround that bypassed standard mouse clicks entirely:

Using the Selection Pane: I opened up Excel's Selection Pane on the far right. This forced the software to look at its backend layer list and lock onto the exact shape I wanted, completely stopping it from clicking the grid behind it.
  Manual Injection: With the shape finally locked in through the sidebar, I clicked into the formula bar and manually typed `=Sheet1!A3` instead of clicking around. It bypassed the error instantly and finally pulled the live data through.
  Formatting Fixes: Once the numbers were linked, they initially turned black and vanished against the dark blue background. I reformatted the text to bold white, scaled up the size, and made sure everything lined up perfectly.

It took a lot of troubleshooting, but wrestling with these bugs taught me way more about how Excel handles objects than a smooth project ever could

<img width="350" height="274" alt="my ecommerce sales dashboard" src="https://github.com/user-attachments/assets/f7e4b17b-4511-4385-997d-67fd691ff3da" />

