#The Goal

We would like to create a compiler plug in to transform a Haskino program written with the shallow embedding into one written with a deep embedding.  We will start with the following simple shallow example:

    loop $ do  
        a <- digitalRead button1  
        b <- digitalRead button2  
        digitalWrite led (a || b)  

We would like to translate this into the following Deep code:

    loopE $ do  
        a' <- digitalReadE (lit button1)  
        b' <- digitalReadE (lit button2)  
        digitalWriteE (lit led) (a' ||* b')  


## Desugar
We start by de-sugaring the do notation:

    loop $ digitalRead button1 >>= 
            \a -> digitalRead button2 >>=
                \b -> digitalWrite led (a || b)

## First set of rules
The first set of transformations involves applying several GHC compiler rules.  The first 3 rules transform the shallow Haskino commands and procedures into their deep versions.
### Apply "loop" Rule
This is simple rule, which just changes the command:  

    forall (m :: Arduino ()). loop m = loopE m

After the rule application, our example is now:

    loopE $ digitalRead button1 >>= 
            \a -> digitalRead button2 >>=
                \b -> digitalWrite led (a || b)

###Apply "digitalRead":

This rule also does a shallow to deep command substitution, but requires applying a abs to the command parameters as well, to transform them into expressions.

    forall (p :: Word8).
    digitalRead p = rep_ <$> (digitalReadE $ abs_ p) 

The example then becomes:  

    loopE $ rep <$> digitalReadE(abs(button1)) >>=  
            (\a -> rep <$> digitalReadE(abs(button2)) >>=  
                (\b -> digitalWrite led (a || b)))  

###Apply "digitalWrite":

This rule also does a shallow to deep command substitution, but requires applying a abs to the command parameters as well, to transform them into expressions.

    forall (p :: Word8) (b :: Bool).  
    digitalWrite p b  
      =  
    digitalWriteE (abs p) (abs b)  

The example then becomes:  

    loopE $ rep <$> digitalReadE(abs(button1)) >>= 
            (\a -> rep <$> digitalReadE(abs(button2)) >>=
                (\b -> digitalWriteE (abs(led)) (abs(a || b))))

###Apply "abs-push-or"

This rule 

    forall (b1 :: Bool) (b2 :: Bool).
    abs_ (b1 || b2)
      =
    (abs_ b1) ||* (abs_ b2)

The example then becomes:  

    loopE $ rep <$> digitalReadE(abs(button1)) >>= 
            (\a -> rep <$> digitalReadE(abs(button2)) >>=
                (\b -> digitalWriteE (abs(led)) ((abs(a) ||* abs(b)))))

###Apply "rep-3rd-monad":

This rule 

    forall (f :: Arduino (Expr Bool)) (k :: Bool -> Arduino b).
    rep_ <$> f >>= k 
      =
    f >>= k . rep_

The example then becomes:  

    loopE $ digitalReadE(abs(button1)) >>= 
            (\a -> digitalReadE(abs(button2)) >>=
                (\b -> digitalWriteE (abs(led)) ((abs(a) ||* abs(b)))).rep).rep

## Non Rule based transformations

###Apply "????-1":

    loopE $ digitalReadE(abs(button1)) >>= 
            (\a' -> let a=rep(a') in digitalReadE(abs(button2)) >>=
                (\b' -> let b=rep(b') in digitalWriteE (abs(led)) ((abs(a) ||* abs(b)))))

###Apply "????-2":

    loopE $ digitalReadE(abs(button1)) >>= 
            (\a' -> digitalReadE(abs(button2)) >>=
                (\b' -> digitalWriteE (abs(led)) ((abs(rep(a')) ||* abs(rep(b'))))))

## Second set of rules
###Apply "abs-rep-fuse"

This rule 

    forall x.
    abs_(rep_(x))
      =
    x

The example then becomes:  

    loopE $ digitalReadE(abs(button1)) >>= 
            \a' -> digitalReadE(abs(button2)) >>=
                \b' -> digitalWriteE abs(led) (a' ||* b')