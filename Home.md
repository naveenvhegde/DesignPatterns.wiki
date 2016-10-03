Welcome to the DesignPatterns wiki!
from telegram.ext import Updater, CommandHandler, MessageHandler, Filters
import logging
import os
from flask import Flask, jsonify

app = Flask(__name__)

# Enable logging
logging.basicConfig(format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
                    level=logging.INFO)

logger = logging.getLogger(__name__)


chat_id = # put your chat ID here


@app.route("/sendtext", methods=["GET"])
def send_message(bot, update):
    bot.sendMessage(chat_id=chat_id, text="Testing API call")
    return jsonify(result={"status": 200})
    
def error(bot, update, error):
    logger.warn('Update "%s" caused error "%s"' % (update, error))
    

def main():
    # Create the EventHandler and pass it your bot's token.
    updater = Updater(os.environ["API_TOKEN"])

    # Get the dispatcher to register handlers
    dp = updater.dispatcher

    # log all errors
    dp.add_error_handler(error)

    # Start the Bot
    updater.start_polling()
    
    app.run(
        host="0.0.0.0",
        port=5000
    )

    # Run the bot until the you presses Ctrl-C or the process receives SIGINT,
    # SIGTERM or SIGABRT. This should be used most of the time, since
    # start_polling() is non-blocking and will stop the bot gracefully.
    updater.idle()


if __name__ == '__main__':
    main()