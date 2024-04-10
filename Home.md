Welcome to the CRC-understanding---GEODataset wiki!

3 datasets are selected. 1. GSE30540
To analyze - PCA plot - in R 
geo_data <- getGEO("GSE30540")
pca_result <- prcomp(t(expression_data))
plot(pca_result$x[,1], pca_result$x[,2],
xlab = "Principal Component 1", ylab = "Principal Component 2",
main = "PCA Plot of Dataset 1", pch = 16, col = "blue")