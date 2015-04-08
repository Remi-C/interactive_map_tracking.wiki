#introduction to the signal manager mechanism
Our plugin uses a lot of signals in very distinct situation. For instance, while browsing the doc in the doc table of the plugin GUI, we use a whole set of signals that are of absolutely no use for tracking or autosave feature.
We designed an abstraction mecanism that permit to group signals into logical groups. That way, activating/desactivating signals is very easy, and one can't forget to activate/desactivate a signal.

We implemented a signal manager trough 2 design pattern:
 - the singleton pattern : it guarantees that there is always one and only one signal manager, and that it can be accessed from everywhere
 - the abstract class pattern: It facilitate create new signals and adding it to a group of the signal manager

# Functionnalities
 * easily group signals, permit to activate/desactivate groups of signal safely
 * thread safe trough singleton
 * easy to acess from a nywhere trough singleton
 * design extensible
 * relatively efficient
 * easy to extend (customize) for other signals

# How to use it 
For a user perspective, 
we first get the signal manager

    self.signals_manager = SignalsManager.getInstance()
then we add a signal to a group of the signal manager
    self.signals_manager.add_timeout(self.qtimer,  # QObject (QTimer)
        self.slot_timeout_qtimer,  # slot when QTimer is timeout
        "QTIMER")  # group
it is then possible to disconnect this signal

    self.signals_manager.disconnect(self.qt_dlg, "currentIndexChanged (const QString &)")

or to disconnect the whole signal group

    # disconnect all signals ("GUI", "QTIMER", ...)
    self.signals_manager.disconnect_all() 
#(advanced) relevant files for dev
 - to extend
   * `signalsmanager.py` : file to define actions and classes 
 - to tweak our signal manager model 
   * `singletons.py` : define a singleton class (inheritance mechanism is not used for the moment) 
   * `signalsmanagerAbstract.py` : Abstract class for signal manager  : abstract class for creation of signal manager. Defines base mechanism for signal handling, group handling. This methods are never directly used. 
   * `signalsmanagerImp.py` : This file implement the detail of each action for signals.

#(advanced) How to extend it
On transmet le qbobject, la signature du signal, le groupe (éventuellement) dans lequel placer le signal,
et on peut spécifier si on souhaite (ou non) connecter directement le signal à l'initialisation (i.e. rajout dans le signalmanager):

    def add(self, qobject, signal_signature, slot, s_group="all", b_connect_signal=True):
    ...

On spécialise le 'add' d'au dessus pour les signaux 'clicked' de l'interface GUI Qt:

    def add_clicked(self, qobject, slot, s_group="all"):
    ...

On spécialise le 'add' d'au dessus pour les signaux 'timeout' pour les QTimer (threads/process):

    def add_timeout(self, qobject, slot, s_group="all"):
    ...

#(very advanced) details about our design 