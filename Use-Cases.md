# Producer use cases

## Graphic designer

1. As a graphic designer, I want to sell the rights to use one of my graphics.

    i. I register my graphic in EtherMarket as my intellectual property.

        a. A link is created on the Ethereum blockchain between my
           private key and my graphic's location on a decentralized
           file storage network, e.g. IPFS. (The file storage network
           must locate resources via their hashes, or else an
           additional hash field must be included in the graphic's
           Ethereum record.)

        b. This should tie into some sort of reporting/reputation
           mechanism eventually, but the initial version will likely
           have to rely on communication via sidechannels to resolve
           intellectual property disputes.

    ii. I create a listing in the producer market for my graphic.

        a. I set a description.

        b. I set any combination of a minimum price, a maximum price,
           and/or a percentage per use. At least one of these must be
           defined, or else a custom smart contract must be provided
           that takes the sale price of the item sold and returns the
           ether sent less the amount owed.

        c. I specify "terms of use" for my graphic, which include a
           text element allowing me to set expectations regarding uses
           for my graphic which I will find acceptable or unacceptable,
           and a field denoting whether I want to manually approve each
           product that wants to use my graphic. I have the option of
           setting a "qualification smart contract" to automatically
           reject, accept, or hold for manual processing any "articles of
           incorporation" that wish to use my product.

        d. My EtherMarket client creates a thumbnail for me and includes
           it in the listing.

        e. Should be some sort of categorization/tagging system in place
           to help others find my graphic.

    iii. I receive payment automatically when a product using my graphic gets sold.

2. As a graphic designer, I want to put one of my graphics on a t-shirt.

    i. I register my graphic on EtherMarket as my intellectual property.

    ii. I search for a "t-shirt production" product from a producer specializing in t-shirts and
        select one with good ratings and "articles of incorporation" consistent with my values.

    iii. I fill out a form that triggers a "qualification smart contract."

        a. The smart contract can be as simple as an "inbox" that
           gets manually checked and responded to, or something
           that automatically responds based on some set of predefined
           conditions.

        b. EtherMarket clients should pre-check qualification smart
           contracts as much as possible beforehand to filter out
           production chains the user obviously does not qualify for.

    iv. I qualify with a producer and a new product is created along with a new production chain.

        a. The articles of incorporation for this production chain
           are composed of the original producer's articles plus the
           smart contract associated with the listing for my graphic.

    v. Since the product in this case is a "consumer product," it is automatically added to the consumer
       market.

3. As a graphic designer, I want to create a production chain from scratch to put a graphic on a t-shirt.

    i. I register my graphic on EtherMarket as my intellectual property.

    ii. I search the producers market for products and producers that can be combined to produce
        t-shirts.

    iii. I combine the smart contracts in listings for products I will be using into the "articles of
         incorporation" for my production chain.

    iv. I add special terms and descriptions of duties for producers I want to include who do not have
        products I can use listed on the open market.

    v. Each product and producer's "qualification smart contract" gets triggered with the articles of
       incorporation. Once my proposed articles of incorporation have been qualified by each participant,
       a t-shirt gets added to the consumer market.

# Consumer use cases

1. As a consumer, I want to buy a t-shirt.

    i. I search the consumer marketplace for t-shirts, filtering by product tags.

    ii. I select a t-shirt and am shown product information and the average reputation of the producers
        in the production chain producing the t-shirt.

        a. I can explore the producers in the production chain,
           seeing each producer's individual reputation.

        b. I can review the articles of incorporation governing the
           production of the t-shirt to see who exactly will be
           receiving my shipping information, how proceeds from the
           sale are to be split up, and how escrow will be handled.

    iii. I fill out and submit a form for my order.

        a. Private data gets sent via Whisper to the order fulfillment
           party specified in the articles of incorporation.

        b. Public data (order number and payment, at the least) gets
           recorded in the Ethereum blockchain, along with a hash of
           the user's private data in order to assist in resolving
           disputes.

    iv. I receive the order and may choose to rate the production chain as a whole or each producer in the chain individually, with my public order data tied to my rating. I myself can also be rated by the production chain as a whole or by each producer individually, with the ratings tied to the public order data.