package com.frxyy.tools;

import android.app.Activity;
import android.content.ClipData;
import android.content.ClipboardManager;
import android.content.Context;
import android.content.Intent;
import android.graphics.Color;
import android.graphics.Typeface;
import android.graphics.drawable.GradientDrawable;
import android.net.Uri;
import android.os.Bundle;
import android.view.Gravity;
import android.view.View;
import android.view.animation.AlphaAnimation;
import android.view.animation.Animation;
import android.view.animation.ScaleAnimation;
import android.widget.LinearLayout;
import android.widget.ScrollView;
import android.widget.TextView;
import android.widget.Toast;

import java.io.InputStream;
import java.io.OutputStream;

public class MainActivity extends Activity {
    private static final String CHANNEL = "https://youtube.com/@frxyy_op";
    private static final int CREATE_CC_FILE = 4102;

    private final int BG = 0xFF080D19;
    private final int PANEL = 0xFF151D32;
    private final int PURPLE = 0xFFB45CFF;
    private final int CYAN = 0xFF29D8F2;
    private LinearLayout page;

    private int dp(float value) {
        return (int) (value * getResources().getDisplayMetrics().density + 0.5f);
    }

    @Override
    public void onCreate(Bundle state) {
        super.onCreate(state);
        getWindow().setStatusBarColor(BG);
        getWindow().setNavigationBarColor(BG);
        buildScreen();
    }

    private GradientDrawable shape(int color, int strokeColor, int radius) {
        GradientDrawable drawable = new GradientDrawable();
        drawable.setColor(color);
        drawable.setCornerRadius(dp(radius));
        if (strokeColor != 0) drawable.setStroke(dp(1), strokeColor);
        return drawable;
    }

    private GradientDrawable gradient(int first, int second, int radius) {
        GradientDrawable drawable = new GradientDrawable(
                GradientDrawable.Orientation.LEFT_RIGHT, new int[]{first, second});
        drawable.setCornerRadius(dp(radius));
        return drawable;
    }

    private TextView makeText(String value, int size, int color, boolean bold) {
        TextView view = new TextView(this);
        view.setText(value);
        view.setTextSize(size);
        view.setTextColor(color);
        view.setGravity(Gravity.CENTER);
        if (bold) view.setTypeface(Typeface.DEFAULT, Typeface.BOLD);
        return view;
    }

    private LinearLayout.LayoutParams params(int width, int height) {
        return new LinearLayout.LayoutParams(width < 0 ? width : dp(width),
                height < 0 ? height : dp(height));
    }

    private void addGap(LinearLayout parent, int height) {
        View gap = new View(this);
        parent.addView(gap, params(1, height));
    }

    private void buildScreen() {
        ScrollView scroll = new ScrollView(this);
        scroll.setFillViewport(true);
        scroll.setBackgroundColor(BG);

        page = new LinearLayout(this);
        page.setOrientation(LinearLayout.VERTICAL);
        page.setPadding(dp(20), dp(22), dp(20), dp(28));
        page.setGravity(Gravity.CENTER_HORIZONTAL);
        page.setBackground(new GradientDrawable(
                GradientDrawable.Orientation.TL_BR,
                new int[]{0xFF21113D, 0xFF10182D, BG}));
        scroll.addView(page);
        setContentView(scroll);

        TextView logo = makeText("FRXYY", 27, Color.WHITE, true);
        logo.setLetterSpacing(0.08f);
        logo.setBackground(gradient(0xFF8E39E8, 0xFF087FAF, 22));
        logo.setElevation(dp(12));
        LinearLayout.LayoutParams logoParams = params(150, 76);
        logoParams.gravity = Gravity.CENTER;
        page.addView(logo, logoParams);
        pulse(logo);

        TextView title = makeText("FRXYY TOOLS", 27, Color.WHITE, true);
        title.setLetterSpacing(0.10f);
        LinearLayout.LayoutParams titleParams = params(-1, -2);
        titleParams.topMargin = dp(18);
        page.addView(title, titleParams);

        TextView subtitle = makeText("YOUR PREMIUM EDITING ZONE", 11, 0xFFB9C5E5, true);
        subtitle.setLetterSpacing(0.15f);
        LinearLayout.LayoutParams subParams = params(-1, -2);
        subParams.topMargin = dp(7);
        page.addView(subtitle, subParams);

        addGap(page, 24);
        LinearLayout status = card();
        TextView statusText = makeText("✦  VERSION 1.1  •  NEON EDITION  ✦", 11, CYAN, true);
        status.addView(statusText, params(-1, 42));
        page.addView(status, params(-1, -2));

        addGap(page, 20);
        sectionTitle("CC PACKS");
        addGap(page, 10);

        LinearLayout ccCard = card();
        TextView ccName = makeText("✦  FRXYY PREMIUM CC", 18, Color.WHITE, true);
        ccCard.addView(ccName, params(-1, -2));
        TextView ccDesc = makeText("Alight Motion XML • Free download", 12, 0xFFB9C5D9, false);
        LinearLayout.LayoutParams descParams = params(-1, -2);
        descParams.topMargin = dp(8);
        ccCard.addView(ccDesc, descParams);

        TextView download = actionButton("⬇  DOWNLOAD CC PACK", true);
        LinearLayout.LayoutParams downloadParams = params(-1, 52);
        downloadParams.topMargin = dp(18);
        ccCard.addView(download, downloadParams);
        download.setOnClickListener(v -> animateClick(v, this::saveCc));
        page.addView(ccCard, params(-1, -2));

        addGap(page, 20);
        sectionTitle("CREATOR ZONE");
        addGap(page, 10);

        TextView youtube = actionButton("▶  OPEN FRXYY YOUTUBE", false);
        page.addView(youtube, params(-1, 52));
        youtube.setOnClickListener(v -> animateClick(v, this::openChannel));

        TextView copy = actionButton("⧉  COPY CHANNEL LINK", false);
        LinearLayout.LayoutParams copyParams = params(-1, 52);
        copyParams.topMargin = dp(10);
        page.addView(copy, copyParams);
        copy.setOnClickListener(v -> {
            ClipboardManager clipboard = (ClipboardManager) getSystemService(Context.CLIPBOARD_SERVICE);
            if (clipboard != null) {
                clipboard.setPrimaryClip(ClipData.newPlainText("FRXYY YouTube", CHANNEL));
                Toast.makeText(this, "Channel link copied!", Toast.LENGTH_SHORT).show();
            }
            animateClick(v, null);
        });

        TextView share = actionButton("↗  SHARE FRXYY TOOLS", false);
        LinearLayout.LayoutParams shareParams = params(-1, 52);
        shareParams.topMargin = dp(10);
        page.addView(share, shareParams);
        share.setOnClickListener(v -> animateClick(v, this::shareApp));

        addGap(page, 22);
        LinearLayout info = card();
        TextView infoTitle = makeText("WHAT'S INSIDE?", 15, Color.WHITE, true);
        info.addView(infoTitle, params(-1, -2));
        TextView infoBody = makeText(
                "• Free CC download\n• One-tap creator channel access\n• Neon animated interface\n• More CC packs can be added in future updates",
                12, 0xFFC1CBE0, false);
        infoBody.setGravity(Gravity.CENTER);
        infoBody.setLineSpacing(dp(6), 1f);
        LinearLayout.LayoutParams bodyParams = params(-1, -2);
        bodyParams.topMargin = dp(12);
        info.addView(infoBody, bodyParams);
        page.addView(info, params(-1, -2));

        TextView footer = makeText("MADE WITH ♥ BY FRXYY_OP", 11, 0xFF8998B8, true);
        LinearLayout.LayoutParams footerParams = params(-1, -2);
        footerParams.topMargin = dp(25);
        page.addView(footer, footerParams);

        // Entrance animation for the complete page.
        AlphaAnimation entrance = new AlphaAnimation(0f, 1f);
        entrance.setDuration(650);
        page.startAnimation(entrance);
    }

    private LinearLayout card() {
        LinearLayout box = new LinearLayout(this);
        box.setOrientation(LinearLayout.VERTICAL);
        box.setGravity(Gravity.CENTER);
        box.setPadding(dp(16), dp(17), dp(16), dp(17));
        box.setBackground(shape(PANEL, 0xFF594078, 20));
        box.setElevation(dp(5));
        return box;
    }

    private void sectionTitle(String value) {
        TextView heading = makeText(value, 14, 0xFFE7D8FF, true);
        heading.setGravity(Gravity.CENTER_VERTICAL);
        heading.setLetterSpacing(0.08f);
        page.addView(heading, params(-1, 28));
    }

    private TextView actionButton(String value, boolean primary) {
        TextView button = makeText(value, 14, primary ? 0xFF07101D : Color.WHITE, true);
        button.setLetterSpacing(0.025f);
        button.setPadding(dp(12), dp(12), dp(12), dp(12));
        button.setBackground(primary
                ? gradient(0xFFB65CFF, 0xFF22D5EC, 16)
                : shape(0xFF202944, 0xFF514274, 16));
        button.setElevation(dp(4));
        return button;
    }

    private void pulse(View view) {
        AlphaAnimation glow = new AlphaAnimation(0.78f, 1f);
        glow.setDuration(1150);
        glow.setRepeatMode(Animation.REVERSE);
        glow.setRepeatCount(Animation.INFINITE);
        view.startAnimation(glow);
    }

    private void animateClick(View view, Runnable action) {
        ScaleAnimation scale = new ScaleAnimation(
                1f, 0.97f, 1f, 0.97f,
                Animation.RELATIVE_TO_SELF, 0.5f,
                Animation.RELATIVE_TO_SELF, 0.5f);
        scale.setDuration(100);
        scale.setRepeatCount(1);
        scale.setRepeatMode(Animation.REVERSE);
        view.startAnimation(scale);
        if (action != null) view.postDelayed(action, 110);
    }

    private void openChannel() {
        try {
            startActivity(new Intent(Intent.ACTION_VIEW, Uri.parse(CHANNEL)));
        } catch (Exception e) {
            Toast.makeText(this, "YouTube could not be opened.", Toast.LENGTH_SHORT).show();
        }
    }

    private void shareApp() {
        Intent share = new Intent(Intent.ACTION_SEND);
        share.setType("text/plain");
        share.putExtra(Intent.EXTRA_TEXT, "Check out FRXYY Tools: " + CHANNEL);
        startActivity(Intent.createChooser(share, "Share FRXYY Tools"));
    }

    private void saveCc() {
        Intent intent = new Intent(Intent.ACTION_CREATE_DOCUMENT);
        intent.addCategory(Intent.CATEGORY_OPENABLE);
        intent.setType("application/xml");
        intent.putExtra(Intent.EXTRA_TITLE, "FRXYY_Premium_CC.xml");
        try {
            startActivityForResult(intent, CREATE_CC_FILE);
        } catch (Exception e) {
            Toast.makeText(this, "File save option is unavailable.", Toast.LENGTH_SHORT).show();
        }
    }

    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        if (requestCode == CREATE_CC_FILE && resultCode == RESULT_OK &&
                data != null && data.getData() != null) {
            try (InputStream in = getAssets().open("FRXYY_Premium_CC.xml");
                 OutputStream out = getContentResolver().openOutputStream(data.getData())) {
                if (out == null) throw new Exception("Output stream unavailable");
                byte[] buffer = new byte[8192];
                int count;
                while ((count = in.read(buffer)) != -1) out.write(buffer, 0, count);
                out.flush();
                Toast.makeText(this, "FRXYY CC saved successfully!", Toast.LENGTH_LONG).show();
            } catch (Exception e) {
                Toast.makeText(this, "Could not save CC. Please try again.", Toast.LENGTH_LONG).show();
            }
        }
    }
}
