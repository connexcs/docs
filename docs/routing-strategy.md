# Routing Strategy

<details> <summary><strong>Document Metadata</strong></summary> <br>

<strong>Category</strong>: Routing / Routing Strategy Configuration<br>
<strong>Audience</strong>: Administrators, Engineers, Network & Operations Team<br>
<strong>Difficulty</strong>: Intermediate to Advanced<br>
<strong>Time Required</strong>: Approximately 1–2 hours<br>
<strong>Prerequisites</strong>: Active ConnexCS account with routing permissions; basic configuration of rate cards and carrier/customer routing; understanding of call flows and routing logic.<br>
<strong>Related Topics</strong>: 
<a href="https://docs.connexcs.com/routing/">Routing Overview</a>, 
<a href="https://docs.connexcs.com/global-routing/">Routing Global</a><br>
<strong>Next Steps</strong>: Choose your routing strategy type (e.g., LCR, Round Robin, Tiered), create the strategy, assign it to a customer or route, configure weights or sequence as needed, and monitor performance for optimal call completion.<br>

</details>

**Management :material-menu-right: Routing Strategy**

A **Routing Strategy** lets you route calls for different providers through the routing engine using a specified set of rules.

It helps with call routing, a necessary mechanic to match operations with business needs.

The **Routing Strategy** screen, located under **Management**, displays existing strategies in an alphabetical list.

## Types of Routing Strategies

With ConnexCS, you can use several types of routing strategies:

| Strategy  | Description|
|----------|-------------|
|**LCR**|Least Cost Routing (LCR) configures parameters to the lowest cost-per-call. |
|**Random**|Routing calls to any random route without any sequence, though you can add weighting. |
|**Round Robin**|System will pick a call route according to a predetermined sequence. |
|**Manual** |Route calls manually as decided.|
|**Reverse LCR**|First, it selects the most expensive route. |
|**Tier**|Tiers in routing strategy allows distribution of calls. You can add as many cards for a customer. The calls get distributed corresponding to the weights assigned to them. It will try one carrier from each rate card.|
|**LCR Performance**| The carrier with the lowest cost gets selected, and out of those carriers with the best performance (connecting to the maximum calls), is given priority. Here, the carrier with the best performance will get used even if its cost is higher than other low-cost carriers.|

## Configure Routing Strategy

Once you create a new **Routing Strategy**, assign it to a customer account.

**Step 1: Add Routing Strategy**

1. In the **Routing Strategy** screen, click :material-plus:.
2. Name the strategy.
3. Select the Strategy type (as defined in Types of Routing Strategies section).
4. Click **`Save`**.

<img src= "/misc/img/weights.jpg" width= "800" style="border: 2px solid #4472C4; border-radius: 8px;">

**Step 2: Assign Routing Strategy to a Customer**

1. Navigate to **Management :material-menu-right: Customer**.
2. Select the customer account.
3. Select **Routing** and then click on the desired Rate Card. The **Edit Ingress Routing** screen opens.
4. Click **Strategy**, and then the blue :material-plus:.
5. Select a strategy from the drop-down list. Note that you can also add a prefix in this screen.
6. Select one or various **Rate Cards** from the drop-down menu.
7. Each card can be associated with a **Weight**. You can assign any numeric value to the **Weight**. The server will distribute the calls to the Rate Cards according to the Weights associated with each card. If the weights of both cards are the same, the calls will be equally distributed. Let's consider a scenario where Carrier1 (Rate Card1) has a 100% ASR and Carrier2 (Rate Card2) has a 50% ASR, and we have given them equal weights. Since Carrier1 has a 100% ASR, it will connect all (100%) the received calls. Since Carrier2 has a 50% ASR, it will only connect 50% of the received calls, and the remaining 50% of the unconnected calls will failover to Carrier1. Thus, Carrier2 will only be able to connect 25% of the total calls, and Carrier1 will connect 75% of the calls.

!!! note "Total Calls = Calls received by Carrier1 and Carrier2"

!!! info "Advanced Customer Routing"
    For more settings under Customer Routing, see [**Advanced Routing Configuration**](/customer/routing/#advanced-routing-configuration).

!!! warning "Default behavior with conflicting Strategies"
    You can set a Customer Rate Card to default to LCR, Random, Round Robin, and Reverse LCR. But, parameters set in a Routing Strategy will override the Customer Rate Card setting if they conflict.

## Blocking Calls

You can also block a call using routing strategy. To block a call,

1. Click **Management :material-menu-right: Customer**.
2. Click a **[Customer Name] :material-menu-right: Routing :material-menu-right: Rate Card**
3. In **Routing**, click **Strategy**.
4. Add the number to block and then select **Drop** as the Strategy.
5. Click **`Save`**.

<img src= "/misc/img/routingdrop.png" width= "400" style="border: 2px solid #4472C4; border-radius: 8px;">

## Troubleshooting

### Routes Show as Removed by Strategy

If a call trace shows **Removed by Strategy** against a provider, the Routing Strategy on the customer's route excluded that provider's rate card.

A **Manual** strategy allows no rate cards except the ones listed in it, and tries them in the listed order. If the customer's rate card uses different provider cards from the ones in the strategy, the strategy removes those routes. This can happen when you build the customer's rate card from a copy of a provider card, because the copy is a separate card with its own ID.

To fix this, make the cards match on both sides:

1. Navigate to **Management :material-menu-right: Routing Strategy**, open the strategy, and note the rate cards it lists.
2. Compare them with the provider cards used by the customer's rate card.
3. Do one of the following:
    + Edit the strategy so that it lists the same provider cards as the customer's rate card.
    + Rebuild the customer's rate card from the provider cards listed in the strategy.
4. Place a test call and check the **Providers** section of the trace to confirm the routes are available.
