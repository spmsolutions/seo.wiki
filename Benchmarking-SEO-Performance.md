Benchmark the SEO and performance impact of your site (config) changes by using various tools and techniques before and after implementing the changes. Here’s how you can measure and compare the differences:

### 1. **Use Google Lighthouse**
   Google Lighthouse is an open-source tool that can be run in Chrome DevTools, from the command line, or as a Node module. It provides a comprehensive analysis of your website’s performance, accessibility, best practices, SEO, and more.

   - **Before Changes**:
     1. Open your website in Google Chrome.
     2. Right-click and select **Inspect** to open DevTools.
     3. Navigate to the **Lighthouse** tab.
     4. Select the categories you want to test (Performance, SEO, Best Practices, etc.).
     5. Run the audit and save the report.

   - **After Changes**:
     1. Deploy your updated site.
     2. Run the Lighthouse audit again.
     3. Compare the reports to see improvements or regressions in SEO and performance scores.

   **Key Metrics to Compare**:
   - SEO score
   - Performance score
   - First Contentful Paint (FCP)
   - Time to Interactive (TTI)
   - Cumulative Layout Shift (CLS)

#### How to Record Metrics:

Reports: Google Lighthouse provides detailed reports after each audit. These reports can be saved as HTML files or JSON files directly from the Lighthouse tab in Chrome DevTools.
Screenshots: You can take screenshots of the scores and key metrics (Performance, SEO, Accessibility, Best Practices) displayed in the Lighthouse UI.
Tracking Tool: Use a spreadsheet to manually record the scores and key metrics (e.g., SEO score, FCP, TTI, CLS) before and after the changes. This helps you compare the impact of your SEO adjustments over time.

#### Dashboard Availability:

No Built-in Dashboard: Lighthouse doesn’t provide a persistent dashboard for tracking results over time. You need to save the reports manually and track the changes in a spreadsheet or other documentation tool.
Automation: If you prefer automation, you can integrate Lighthouse with CI/CD pipelines (e.g., using Lighthouse CI) to continuously monitor and compare performance metrics.

### 2. **Google Search Console**
   Google Search Console (GSC) helps you monitor your website’s presence in Google Search results.

   - **Before Changes**:
     1. Review your site’s current performance in GSC, focusing on metrics like clicks, impressions, average position, and coverage issues.
     2. Note any existing SEO warnings or errors.

   - **After Changes**:
     1. After deploying your changes, wait for a few days to a week.
     2. Check GSC again to see if there are improvements in search performance, indexing, or resolved SEO issues.

   **Key Metrics to Compare**:
   - Click-through rate (CTR)
   - Index coverage
   - Core Web Vitals (LCP, FID, CLS)
   - Average search position

### 3. **WebPageTest**
   WebPageTest is another tool that allows you to test the performance of your website from different locations and browsers.

   - **Before Changes**:
     1. Run a test on WebPageTest.org by entering your site’s URL.
     2. Review the detailed performance analysis and metrics.

   - **After Changes**:
     1. Run the test again after deploying the new configuration.
     2. Compare the results for load times, rendering times, and overall performance.

   **Key Metrics to Compare**:
   - Load time
   - First Byte Time (TTFB)
   - Start Render Time
   - Speed Index

### 4. **SEO Tools (e.g., Ahrefs, SEMrush, Moz)**
   These platforms offer detailed SEO audits and tracking over time.

   - **Before Changes**:
     1. Run a full SEO audit of your site using one of these tools.
     2. Document current keyword rankings, site health score, and any detected issues.

   - **After Changes**:
     1. Re-run the audit after making changes.
     2. Monitor the site’s keyword rankings and site health over time to see the impact.

   **Key Metrics to Compare**:
   - Domain Authority
   - Organic keyword rankings
   - Backlinks and referring domains
   - Site health score

### 5. **Tracking User Engagement with Analytics**
   Using Google Analytics or another analytics platform, you can measure changes in user behavior that may result from your SEO optimizations.

   - **Before Changes**:
     1. Analyze key engagement metrics such as bounce rate, average session duration, and page views per session.
   
   - **After Changes**:
     1. Track these metrics again after deploying your updates.
     2. Look for improvements in user engagement, which can be a good indirect indicator of better SEO.

   **Key Metrics to Compare**:
   - Bounce rate
   - Average session duration
   - Page views per session
   - Conversion rate (if applicable)

### Summary

By comparing these benchmarks before and after your changes, you can quantitatively assess the impact of your SEO configurations. Tools like Google Lighthouse, Google Search Console, WebPageTest, and SEO auditing platforms can provide valuable insights into how your changes are improving or affecting your site's performance and search engine visibility.