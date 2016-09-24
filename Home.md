
###requestLayout，invalidate，postInvalidate的分析
######invalidate
view的方法：invalidate
	public void invalidate(Rect dirty) {
        if (ViewDebug.TRACE_HIERARCHY) {
            ViewDebug.trace(this, ViewDebug.HierarchyTraceType.INVALIDATE);
        }

        if ((mPrivateFlags & (DRAWN | HAS_BOUNDS)) == (DRAWN | HAS_BOUNDS)) {
            mPrivateFlags &= ~DRAWING_CACHE_VALID;
            final ViewParent p = mParent;
            final AttachInfo ai = mAttachInfo;
            if (p != null && ai != null) {
                final int scrollX = mScrollX;
                final int scrollY = mScrollY;
                final Rect r = ai.mTmpInvalRect;
                r.set(dirty.left - scrollX, dirty.top - scrollY,
                        dirty.right - scrollX, dirty.bottom - scrollY);
                mParent.invalidateChild(this, r);
            }
        }
    }


2.调用mParent.invalidateChild(this, r);这里的是ViewParent中的方法。viewparent中有这个方法：
	 public void invalidateChild(View child, Rect r);

3.viewroot实现了viewparent类
	public final class ViewRoot extends Handler implements ViewParent,
        View.AttachInfo.Callbacks {
4.在viewroot中的invalidate中调勇scheduleTraversals();
5.在上面的方法中会调用消息
	public void scheduleTraversals() {
        if (!mTraversalScheduled) {
            mTraversalScheduled = true;
            sendEmptyMessage(DO_TRAVERSAL);
        }
    }

6.发送消息，调用handleMessage处理消息，调用performTraversals();


#####postinvalidate

在view中：
    public void postInvalidate() {
        postInvalidateDelayed(0);
    }

2.
	    public void postInvalidateDelayed(long delayMilliseconds) {
        // We try only with the AttachInfo because there's no point in invalidating
        // if we are not attached to our window
        if (mAttachInfo != null) {
            Message msg = Message.obtain();
            **msg.what = AttachInfo.INVALIDATE_MSG;**
            msg.obj = this;
            mAttachInfo.mHandler.sendMessageDelayed(msg, delayMilliseconds);
        }
    }

3.最后发送消息到了viewroot中
	    public void handleMessage(Message msg) {
        switch (msg.what) {
        **case View.AttachInfo.INVALIDATE_MSG:**
            ((View) msg.obj).invalidate();

最后调用了invalidate的方法。