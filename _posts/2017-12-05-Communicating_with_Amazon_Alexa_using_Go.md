---
title:  Communication with Amazon Alexa via HTTPS using Go
layout: post
author: Damir Cavar
date:   2017-12-05 00:35:00 -0400
description: "Example Go HTTPS server for building a custom Amazon Alexa Skill that communicates with local NLU and NLP pipelines via XML-RPC and JSON."
keywords: "Amazon Alexa, Go, Golang, HTTPS, Custom Skill, XML-RPC, JSON, NLP, NLU"
permalink: communicating_with_amazon_alexa_via_https_using_golang
categories: code, Go
tags: Amazon Alexa Go Golang HTTPS JSON XML-RPC
---

## Communicating with Amazon Alexa via HTTPS using a Curtom Skill programmed in Go

You can use Go to set up a server that communicates to Amazon Alexa via HTTPS and your personal NLU or NLP pipeline. See for an example the GitHub repo at:

[https://github.com/dcavar/alexa_https](https://github.com/dcavar/alexa_https)

This is using HTTPS to communicate with the Amazon server, XML-RPC (over HTTP) to communicate with local NLP components, and JSON parsing into Go-struct data structures.

"Go Alexa!"

Have fun!

DC
