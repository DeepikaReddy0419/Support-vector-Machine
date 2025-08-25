This project utilizes a Support Vector Machine (SVM) to build a robust model for detecting fraudulent credit card transactions. The notebook walks through a complete machine learning pipeline, focusing on the unique challenges presented by highly imbalanced datasets.

Key components of this project include:

Data Loading & Preprocessing: The credit card transaction dataset is loaded and examined for missing values and duplicates. The highly imbalanced nature of the data (where fraudulent transactions are rare) is a central focus, and techniques like Oversampling are used to address it.

Exploratory Data Analysis (EDA): The notebook performs a detailed EDA to understand the dataset's characteristics, including visualizing the distribution of features and the class imbalance. This step is crucial for informing subsequent modeling choices.

Model Building & Training: A linear kernel SVM is trained on the preprocessed data. The model is configured to handle the imbalanced classes, demonstrating a practical approach to building an effective fraud detection system.

Evaluation: The model's performance is rigorously evaluated using metrics such as the confusion matrix and classification report. These metrics provide a comprehensive view of the model's ability to correctly identify both fraudulent and legitimate transactions, which is essential for real-world applications.
