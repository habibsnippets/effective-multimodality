# Do VLMs do ankh mai choli?

Do VLMs discard the vision information in the later layers and completely rely on the textual information that they possess? While doing experimentation do improve the quality of VLMs by giving them explanations for why one option was correct and why the other options were wrong - i forced the model to generate expalanations of the same - hey babes why do you think option B would the right option ( when option A was the correct one) - the response was always this made up reason - o i see a clock in the tower so it might be a clock tower - bro there is no clock there, it is a bloody light house, that is a light - you gave the correct explanation when the option was a light house and now you are making shit up. this made me realise something is wrong - why is it doing like this , see i am no expert but my first guess was hmmmm it is not looking at the image, it is just looking at the option and noticing the word clock tower and then justifying it.

so come to think of it if visual information is discarded then it means that :

* benchmark scores are misleading as hell - i wont trust them ngl
* if the visual signal is dying in the deeper layer then what is the point of scaling these visual encoders? we are just wasting time and our resources.
* and for all the tasks that require visual reasoning the entire paradigm of visual tokens -> LLM may be nothing but a scam

## the 3 challenges

### ch 1 : modality collapse:
saying that the visual info signal is gone is easy but how it happens internally - idk, which layer has the info and which does not is a challenging thing to do (as of now, i need to read papers ughghhghghg)

### ch2: causal vs correlational collapse:

### ch 3: compuational tractability

## what the fuck do i think vlms are doing?
see i believe for now that visual signal is a scam. a good example gpt gave was that 
> Imagine you're a translator at a UN conference. You hear a speech in Mandarin (vision) and must relay it to an English-speaking diplomat (the language model). You have two options: Option A (Genuine Multimodal Reasoning): You hold the Mandarin meaning in your head while constructing the English reply, constantly cross-referencing both representations as you reason. Option B (Modality Collapse): You immediately translate the Mandarin into English notes in the first 30 seconds, then reason entirely from your English notes for the next hour. The original Mandarin is effectively gone.

the modality collpse hypo states that VLMs are doing option B. the visual tokens get translated into LLMs linguistic geometry in the early passes itself and thus all the further reasoning done by our so called VLM is purely linguistic.

Now how to measure? how to see whehter the signal is there or is it getting rejected earlier in the pass?

you can think that o image tokens and text tokens will be there so we will find cosine similarity between them at layer k , if these are similar it means that the signal has passed and our hypo is wrong but if not - then boom boom

but cosine similarity wont work - why? because the the image and text spaces have different dimensionalities .

better idea : [CKA](https://arxiv.org/pdf/1905.00414)

what is this paper all about ( not going much deep )

ask this question to yourself : " do vision and language models learn aligned representations?"

