# PCA Image Reconstruction

This project demonstrates **Principal Component Analysis (PCA)** applied on an image, as part of the **Numerical Analysis** course.

## Purpose
- Reduce the dimensionality of the image while keeping essential information.
- Observe how the image changes when reconstructed using a limited number of principal components.
- Demonstrate PCA for **data compression**, **feature extraction**, and **visualization**.

## Method
1. Convert the original image to grayscale and double type.
2. Center the data and compute the covariance matrix.
3. Calculate eigenvalues and eigenvectors, then select the top `k` principal components.
4. Project the image onto these components and reconstruct it.
5. Display the original and PCA-reconstructed images side by side.

## Usage
- Adjust the `k` value in the code to see how the reconstruction quality changes.
- Lower `k` keeps general shapes but loses details; higher `k` preserves more information


## MATLAB Code

```matlab
% Principal Component Analysis
% Load image and convert to grayscale
image = imread('indir (2).jpeg');
grayImage = rgb2gray(image);

% Convert to double
X = double(grayImage);
[rows, cols] = size(X);
X_centered = X - mean(X,1);  

% Covariance and eigen decomposition
C = cov(X_centered);
[V,D] = eig(C);
[eigenvaluesSorted, idx] = sort(diag(D),'descend');
V_sorted = V(:, idx);

% Select top k principal components
k = 50; 
V_k = V_sorted(:,1:k);

% Project and reconstruct the image
X_reduced = X_centered * V_k;
X_reconstructed = X_reduced * V_k' + mean(X,1);

% Display original and reconstructed images side by side
figure;
subplot(1,2,1);
imshow(uint8(grayImage));
title('Original Image');

subplot(1,2,2);
imshow(uint8(X_reconstructed));
title(['PCA Reconstructed (k=' num2str(k) ')']);
