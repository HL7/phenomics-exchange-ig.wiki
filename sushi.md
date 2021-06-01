# Sushi

SUSHI (“SUSHI Unshortens ShortHand Inputs”) is a reference implementation of an interpreter/compiler for the FSH language.

Installation


Install and check sushi.
```
$ npm install -g fsh-sushi
$ sushi -h
```

## Running Sushi

To run sushi on this ig, do the following.

```
$ sushi . -o <name of output directory>
```


## Running the publisher
First update the FHIR publisher (this needs to be done only once)
```
$ ./_updatePublisher.sh
```
This will create a directory called ``input-cache`` with the publisher tool.

## Creating the output

```
$./_geneonce.sh
```

The output files are placed in a new directory called ``output``.
