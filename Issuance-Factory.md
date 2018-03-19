## Concept Introduction
In the last episodes of the guide we [issued a currency](https://github.com/colucom/CLN-solidity/wiki/Currency-Factory) with the `CurrencyFactory`, and [learned](https://github.com/colucom/CLN-solidity/wiki/Market-Maker#concept-introduction) the benefits of autonomous liquidity providers, especially for Community Currencies. We [walked through](https://github.com/colucom/CLN-solidity/wiki/Market-Maker#interacting-the-market-maker) the features of `ElliplseMarketMaker`, and dived into the [math behind](https://github.com/colucom/CLN-solidity/wiki/Market-Maker#the-math-behind)  (gosh, we even realized what's that 'ellipse-thingy' means).

We have got through a lot together, but be sure that I left the good parts to the end. In this chapter, I will explain the crowdfunding issuance of Community Currencies with `IssuanceFactory` contract. Without further ado, let's give the [Power to the People](https://www.youtube.com/watch?v=4Epue9X8bpc) and rock on.

As you might noticed, the currency's life cycle divided into two stages.
- The first stage is the currency issuance. We reviewed this in chapter one, where I have inserted CLN into `CurrencyFactory` and received CC back. With `CurrencyFactory` contract, only the issuer can exchange the CLN/CC at this stage. When the issuer acquired enough CC, he finishes this stage calling `openMarket` function.
- At the second stage every participant can perform CLN/CC exchange, interacting directly with the dedicated `MarketMaker`. So this stage is the same for all currencies, no matter how they were issued. We did this in chapter two.

It's important to not that in both stages the exchange rate is calculated by the the same `MarketMaker`'s formula. The only advantage that the issuer has is timing. He's the first one to use the formula and he decides when he wants to open the market for everybody else. So because of the properties of the formula the issuer has a better exchange rate.

As you might have guessed, `IssuanceFactory` suggest a new model for currency issuance. First of all, and I want to say it one more time, *everyone* can participate in the issuance! Second, everyone get's the same exchange rate. How's that possible :open_mouth: ? Especially after all that stuff I told about the mechanical market making and [all that math](https://github.com/colucom/CLN-solidity/wiki/Market-Maker#the-math-behind)? Well, there's two points:
- That price doesn't hold for ever
- The amount of tokens that can be bought for this stable price is limited.

So you better catch the train. But, why should the issuer create Community Currency in such way? After all, he is giving up his precedence advantage. First, he doesn't have to gather all CLN funds himself. Secondly, well, I reveal this later. But there's a bonus :wink:, remember there's an ellipse equation that must hold and just think about the math..