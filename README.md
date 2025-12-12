# Retail-Stationery-Graph-database
This project explores how graph databases can be used to analyze customer behavior and product interactions in a retail stationery shop. Built as part of a Dublin Business School coursework project, it demonstrates how Neo4j and Cypher can answer real-world retail analytics questions that are difficult to model in traditional relational databases.


📌 Project Overview

We modeled a subset of a stationery retail shop containing:

23 nodes (customers + products)

83 relationships, such as:

viewed_product

add_to_cart

purchased

abandoned_product

The model was designed in Arrows.app and exported into Cypher for execution inside a Neo4j Sandbox.

📁 Repository Structure

This repository includes a zip folder with two main Cypher files:

1. create.cypher

This file contains all Cypher statements required to create the entire graph, including:

Node creation

Relationship creation

Property assignments

Use this file to build the initial database from scratch.

2. test.cypher

This file includes all the analytical Cypher queries used to answer the research questions of the project.
These queries test the structure created by create.cypher and validate whether the graph supports the intended use cases.

🎯 Analytical Questions Covered

The project answers:

Which products are most commonly purchased after buying a specific item?

What do customers with similar purchase histories tend to buy next?

For abandoned carts, what products were ultimately purchased?

Which product combinations lead to repeat purchases?

Which products were viewed more than three times before being added to cart?

Which products have the shortest view-to-purchase time?

🧠 Skills & Technologies Used

Neo4j Graph Database

Cypher Query Language

Graph Data Modeling

Arrows.app

Data exploration & retail analytics

🚀 Getting Started

Open Neo4j Sandbox or run Neo4j locally

Run create.cypher ( or open the file in notepad and manually copy paste to console ) to generate the full graph

Run test.cypher ( or open the file in notepad and manually copy paste to console ) to execute and verify the analytical queries

Visualize the graph using:

MATCH (n) RETURN n;

🤝 Contributors

Raj Parmar

Nitin Umesh

Raphaël Roubaud
