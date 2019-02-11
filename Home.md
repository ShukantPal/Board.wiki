# Introduction

Board is a event-based, multi-threaded, and **Android-compatible** java library that will reduce the time it will take you to design your own board game significantly. Its model is designed to include all nuances and exceptions that your board game has that makes it unique.

By implementing a `BoardPlatformProvider`, you will be able to **fully customize threading** in your application - including when and how various tasks are executed by Board.

The only component that you will be **required to extend** will be the `Board` class. The board class holds active pieces in a 2D rectangular coordinate system.