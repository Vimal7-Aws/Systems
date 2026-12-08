import random
import uuid
from typing import TypedDict
import logging

from langgraph.graph.state import CompiledStateGraph, StateGraph, START, END
from graphs_files.checkpoint_utils import PostgresCheckpointer


logger = logging.getLogger(__name__)
logging.basicConfig(level=logging.INFO, format="%(asctime)s %(name)s %(levelname)s %(message)s")

from langchain_core.language_models import BaseChatModel
from langchain_core.runnables import RunnableConfig
from langchain_google_genai import ChatGoogleGenerativeAI
from langgraph.graph.state import CompiledStateGraph, StateGraph, START, END
from langgraph.runtime import Runtime
from langgraph.types import RetryPolicy