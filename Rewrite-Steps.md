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
        digitalWrite (lit led) (a' ||* b')  


## Desugar
We start by de-sugaring the do notation:

    loop $ digitalRead button1 >>= 
            \a -> digitalRead button2 >>=
                \b -> digitalWrite led (a || b)

## First set of rules
### Apply "loop" Rule  
  forall (m :: Arduino ()). loop m = loopE m

    loopE $ digitalRead button1 >>= 
            \a -> digitalRead button2 >>=
                \b -> digitalWrite led (a || b)

###Apply "digitalRead":

    loopE $ rep <$> digitalReadE(abs(button1)) >>= 
            (\a -> rep <$> digitalReadE(abs(button2)) >>=
                (\b -> digitalWrite led (a || b)))

###Apply "digitalWrite":

    loopE $ rep <$> digitalReadE(abs(button1)) >>= 
            (\a -> rep <$> digitalReadE(abs(button2)) >>=
                (\b -> digitalWriteE (abs(led)) (abs(a || b))))

###Apply "abs-push-or"

    loopE $ rep <$> digitalReadE(abs(button1)) >>= 
            (\a -> rep <$> digitalReadE(abs(button2)) >>=
                (\b -> digitalWriteE (abs(led)) ((abs(a) || abs(b)))))

###Apply "rep-3rd-monad":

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

    loopE $ digitalReadE(abs(button1)) >>= 
            \a' -> digitalReadE(abs(button2)) >>=
                \b' -> digitalWriteE abs(led) (a' ||* b')