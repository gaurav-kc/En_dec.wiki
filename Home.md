For any reason like (storing files such that they cannot be opened by anyone else, or chunk bunch of files into fixed sized chunks say 1GB to easily upload and store it on cloud, or any other reasons) you might require to convert some files into fixed sized chunks. The first component of the project (the process of encoding) is dedicated to do this. 

The encoding and decoding processes work in a pipeline fashion to make it customizable. In short 

files -> encoding -> chunks 

chunks -> decoding -> files 

Additional details in respective section.