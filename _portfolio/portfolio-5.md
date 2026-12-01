---
title: "Twitter Healthcare Expert Finder and Analysis Tool"
excerpt: |
    The Twitter Healthcare Expert Finder and Analysis Tool is an innovative system tailored to sift through the digital noise and accurately identify medical professionals on Twitter. This tool is instrumental for users seeking reliable health information, offering a gateway to verified medical expertise. By harnessing the power of advanced data mining techniques and Twitter's expansive API, the application excels in pinpointing authentic voices in healthcare amidst the vast social media landscape.
    
    <figure class='project-media'><img src='/images/portfolio/twitter-expert-results.png' alt='Classifier comparison, confusion matrix and learning curve for the medical expert classifier'><figcaption>Expert vs non-expert classification on 1,040 labelled users (5-fold cross-validation)</figcaption></figure>

    <div>
         <p><strong>Key Features:</strong></p>
        <ul>
            <li><strong>Data Extraction:</strong> Processes over 10,000 tweets daily using Twitter's robust API.</li>
            <li><strong>Tweet Classification:</strong> Employs advanced NLP techniques for precise categorization.</li>
            <li><strong>Real-time Analytics:</strong> Features an integrated dashboard to monitor and analyze expert activity and engagement.</li>
        </ul>     
    </div>
collection: portfolio
thumb: "/images/portfolio/twitter-expert-results.png"
tag: "Data mining"
summary: "Classifies tweets to find genuine medical experts on Twitter."
---

## Overview 
The Twitter Healthcare Expert Finder and Analysis Tool is designed to streamline the identification and classification of medical experts on Twitter. Utilizing a combination of real-time data extraction and advanced natural language processing, this tool delivers a reliable list of healthcare professionals, ensuring users have access to trustworthy medical information.

<figure class='project-media' style='max-width:100%'><img src='/images/portfolio/twitter-expert-results.png' alt='Classifier comparison, confusion matrix and learning curve for the medical expert classifier' style='max-height:none'><figcaption>(a) Accuracy and F1 of four classifiers; (b) confusion matrix and (c) learning curve of the random forest. 5-fold stratified cross-validation on 1,040 labelled users.</figcaption></figure>

## How It Works 
The tool leverages Twitter's API to continuously extract tweets, employing sophisticated algorithms to categorize and analyze the content. A user-friendly dashboard presents these analytics, enabling users to quickly identify and follow credible medical experts and access their insights on important health topics.

## Main Features 
- **Data Extraction**: Uses Twitter's API for daily processing of extensive tweet volumes.
- **Tweet Classification**: Advanced NLP techniques ensure tweets are accurately classified, distinguishing genuine medical advice from general information.
- **Real-time Analytics**: An integrated dashboard provides immediate tracking and analytical capabilities to assess the engagement levels of identified experts.

## Technical Specifications 
- **Data Processing**: Utilizes Python and Pandas for efficient data handling.
- **Machine Learning**: Leverages Scikit-Learn for robust machine learning processes.
- **Twitter Data Extraction**: Implements Tweepy for comprehensive Twitter data retrieval.
- **Web Application**: Developed with Flask for a dynamic and responsive user experience.

## Classification Results
Each user is represented by the text of their recent tweets (cleaned, stop words removed, lemmatized) as a bag-of-words vector. The labelled data in the repository has 1,040 users: 674 medical experts and 366 non-experts. With 5-fold stratified cross-validation, a random forest (300 trees, maximum depth 12) reaches 84% accuracy and an F1 score of 0.88 for the expert class, with 93% of experts correctly identified. Linear SVM and logistic regression perform similarly; Naive Bayes is lowest. The learning curve shows the validation score levelling off near 0.88 while the training score stays a few points higher, so more labelled users would help mainly at the margin.

<a href="https://github.com/mdalmaruf/Data-mining-Finding-Medical-Experts-in-Twitter" style="color:#52adc8;"><strong>View the project on GitHub ![GitHub](/images/icons8-github-30.png)</strong></a>
